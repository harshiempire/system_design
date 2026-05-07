# Network Communication Tax

**One-line summary:** A network call isn't "a function call over the wire" — it's a stack of mandatory fees: DNS, TCP handshake, TLS, kernel context switch, and congestion. Understanding the line items tells you when to pay them and when to avoid them entirely.

## Why It Matters
The biggest trap for junior and mid-level engineers is the **fallacy of the local call** — code that looks like `user = db.fetchUser(id)` looks like a function call, but it's actually a physical signal traveling through cables, switches, routers, and two OS kernels. If you can't see the tax in the code, you'll pay it without realizing it — often in a loop, 50 times per request.

## The Tax Bill, Line by Line

Using Video 1's human-scale analogy (1 CPU cycle = 1 second):

| Layer | Cost | Human equivalent |
|---|---|---|
| L1 cache hit | ~0.5 ns | 1 second |
| RAM access | ~100 ns | 3 minutes |
| Same-datacenter network call | ~500,000 ns (0.5 ms) | **11 days** |

Every line item below is part of why that network call costs 11 days.

---

### 1. DNS Resolution (~1–10ms)
You have a hostname (`api.payments.internal`). Your machine doesn't know the IP. It checks its local cache — if it's not there, it sends a UDP packet to a DNS server. If that server doesn't know, it asks another. A well-tuned system adds 1ms. A cold cache or misconfigured TTL adds 10ms.

This happens *before your request even starts.*

**Mitigation:** Keep DNS TTLs short enough to catch updates but long enough to stay cached. In services that make many outbound calls, pre-resolve hostnames at startup.

---

### 2. TCP Handshake (~1 RTT)
TCP is stateful but the wire is stateless. To create the illusion of a connection, you must do the three-way handshake: SYN → SYN-ACK → ACK. That's one full round-trip with **zero bytes of application data sent**.

If your RTT is 85ms (SF to London), you've spent 85ms just saying hello.

**Mitigation:** Connection pooling — pay the handshake once, reuse the connection for many requests. HTTP/2 multiplexing goes further: one connection, many parallel streams (see [[serialization_formats]]).

---

### 3. TLS Handshake (~1–2 RTTs + CPU)
You need encryption. After TCP, you exchange certificates, agree on a cipher, generate session keys.
- TLS 1.2: 2 more round-trips
- TLS 1.3: 1 round-trip
- Zero-RTT (TLS 1.3 + QUIC): repeat connections can skip this entirely

Plus CPU cost: RSA or elliptic curve math to verify certificates. This is compute tax on top of network tax.

**Full cost for an SF→London HTTPS (HTTP/1.1, TLS 1.2) page load:**
- TCP handshake: 85ms
- TLS handshake (2 RTTs): 170ms
- HTTP request + response: 85ms
- **Total: 340ms before any application code runs**

Humans perceive delay above ~100ms. You've already tripled that before touching the database.

---

### 4. Kernel Context Switch (per packet)
Your application lives in user space. The network card is managed by the kernel. When data arrives, the kernel receives it, copies it from kernel memory to application memory (a syscall), and switches back.

At thousands of small requests per second, your CPU spends more time switching between user and kernel mode than running business logic. This is why high-performance networking like DPDK and eBPF exists — they let the application talk directly to the hardware, bypassing the kernel tax entirely.

---

### 5. Congestion and Packet Loss (random 100x tax)
The network is a shared resource. If a switch gets congested, it drops packets. TCP detects the loss and retransmits — but now your 1ms request just became 200ms because of a timeout. This is the tail latency from [[percentiles_and_distributions]]. The tax isn't a flat fee — it randomly jumps 100x because of someone else's traffic.

---

## Speed of Light: The Uncheatable Floor

Beyond protocol overhead, physics sets a hard floor. Light in fiber travels at ~200,000 km/s.

SF to London = 8,500 km → round trip = 17,000 km → **minimum 85ms**, even with perfect software.

You cannot optimize below this. You can only **move the endpoints closer together**.

This is the architecture-level implication of latency numbers that people miss: optimizing code doesn't help when 340ms of your latency is just saying hello to a server 8,500km away.

---

## QUIC / HTTP3: Rethinking the Stack

QUIC (the protocol under HTTP/3) is a first-principles redesign that recognizes the modern web has frequent, short connections — not the rare, long-lived connections TCP was built for.

QUIC combines the TCP handshake and TLS handshake into one. Instead of:
- TCP handshake (1 RTT) → TLS handshake (1–2 RTTs) → request (1 RTT) = **3–4 RTTs**

You get:
- Combined handshake (1 RTT) → request (1 RTT) = **2 RTTs**
- Zero-RTT for repeat connections: **1 RTT**

The 340ms SF-London example drops to ~170ms, or 85ms for returning users. Not magic — just eliminating handshake waste.

---

## CDN = Caching the Handshake

A CDN is not just "a cache for files." Its deeper purpose is to **move the handshake closer to the user**.

Without CDN: User in SF → server in London = 85ms RTT → 340ms to start a connection.

With CDN: User in SF → CDN edge in SF = 5ms RTT → 10ms to start a connection. The edge server then maintains a **warm, persistent connection** to the London origin server. The user never pays the 85ms RTT for the handshake.

The CDN is caching the TCP and TLS setup cost, not just the content. See [[cdn]] (stub) for deeper coverage.

---

## How to Minimize the Tax

### Rule 1: Batch — pay the tax once
Don't ask for a user's name, then their avatar, then their bio in three sequential calls. Ask for the full profile in one call. You pay the network tax once instead of three times.

This is the single most common optimization with a 10x performance yield. If you see N sequential network calls to the same service in your code, that's almost always a batching opportunity.

### Rule 2: Chunky, not chatty
A **chatty** API requires the client to know too much and ask many questions to assemble a view. Each question is a round-trip.

A **chunky** API has the server (which has low-latency access to the database) assemble everything the client needs for a screen and return it in one response.

Designing for chunkiness means thinking about **data locality** — keep data close to the compute that needs it. Every time you split a service and those services need to talk constantly, you've turned free local function calls into expensive network calls.

### Rule 3: Challenge the microservice boundary
Microservices are a tax nightmare from a physics perspective. If service A and service B are in constant high-frequency communication, from a networking standpoint, they shouldn't be two services. The decision to split a service should account for the communication cost introduced by the split.

---

## Common Mistakes

- **Making network calls inside loops.** 50 Redis calls per request is not "using Redis." It's 50 round-trips. Batch into a single `MGET`.
- **Ignoring connection pooling.** If your Redis or Postgres client opens a new connection per request, you're paying the TCP + TLS handshake on every single query. Use a connection pool.
- **Treating microservice boundaries as free.** Every service split turns local function calls into network calls. At high call frequency, this is a real cost — not a theoretical one.
- **New TLS connection per request.** This is the TLS + TCP handshake tax paid repeatedly. Persistent connections + HTTP/2 multiplexing amortize this to near zero.

## Connections
- [[latency_numbers]] — the raw numbers behind why each tax layer costs what it costs
- [[serialization_formats]] — the next layer of tax: how you encode data on the wire
- [[caching]] — CDN caches content AND the connection setup cost
- [[tail_latency_amplification]] — congestion is one source of P99 spikes
- [[back_pressure]] — what happens when network tax accumulates and queues fill
- [[four_golden_signals]] — traffic and saturation signals catch network tax problems early

## Sessions
- [[2026-05-07_cdn_tcp_tls_nginx]] — Claude — NAT silent kill (350s); TCP/TLS handshake cost made concrete with eksaq.in Postman timing
- [[2026-05-07_chatgpt_nginx_keepalive_tcp]] — ChatGPT — keepalive_timeout 65 found in live nginx.conf; nginx epoll architecture

## Open Questions
- HTTP/2 multiplexing solves the connection-per-request problem. Does gRPC streaming solve the request-per-event problem (e.g., real-time updates)?
- At what frequency of inter-service communication does it make sense to co-locate two microservices vs. keep them separate and use connection pooling?
- How does service mesh (Istio) proxy overhead add to the network tax? Is mTLS at the sidecar layer a net win or does it add meaningful latency?
