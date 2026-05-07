# DNS (Domain Name System)

**One-line summary:** DNS is a distributed, hierarchical, eventually consistent database that resolves human names to machine IPs — and it's the first load balancer in your stack, steering users before they ever reach your servers.

## Why It Matters
Every request begins with DNS. Before a TCP handshake, before TLS, before your load balancer sees a single byte — the user's machine has to ask "where is this thing?" A misconfigured TTL or a cold DNS cache adds 10–50ms of invisible latency. Worse, if DNS is broken, your entire service vanishes even if every server is healthy. It's also where global traffic steering happens: GeoDNS lets you route a Tokyo user to a Tokyo data center at the very first hop.

## How It Works

### The Lookup Chain
DNS is a recursive game of "I don't know, go ask my boss":

1. **Recursive Resolver** — usually your ISP or Cloudflare (1.1.1.1). It's the proxy that asks everyone else on your behalf. If it has the answer cached, you're done immediately.
2. **Root Name Servers** — 13 logical servers (A–M) that are the ground truth of the internet. They don't know IPs. They only know who manages each TLD. Principle: *the more important you are, the less you know.*
3. **TLD Servers** — know which authoritative server owns a given domain (e.g., `.com` TLD server knows Netflix manages its own records).
4. **Authoritative Name Server** — the only server that has the actual A record (IP address). Netflix's own servers.

This chain only happens on a cache miss. With warm caches, the resolver answers immediately.

### Protocol: UDP on Port 53
DNS uses UDP, not TCP. (refer: [[dns_uses_tcp]]) Reason: TCP requires a three-way handshake before sending data — adding a full RTT just to look up an address. UDP fires and forgets. If the packet drops, the resolver retries. The trade-off: DNS packets can be lost silently, turning P99 latency invisible. **DNS is often the silent killer of P99s.**

### TTL — The Memory of the Internet
Every DNS record has a TTL (time to live). After it expires, downstream caches must re-query.

| TTL | Trade-off |
|---|---|
| High (24 hours) | Fast (everything is cached) but you lose agility — if your datacenter burns, you can't redirect for 24 hours |
| Low (60 seconds) | Agile (changes propagate fast) but every user pays the DNS tax every minute |

When you design a global system, TTL is an architecture decision, not a config detail.

## GeoDNS — DNS as a Load Balancer
An authoritative server can inspect the source IP of the incoming query and return different A records based on geography:
- Request from Tokyo → IP of Tokyo datacenter
- Request from Paris → IP of Dublin datacenter

You're steering the user before they've sent a single byte of application data. DNS is the first load balancer in your stack. This is how companies like Netflix and Cloudflare route global traffic with near-zero overhead.

## Trade-offs

| Choice | Benefit | Cost |
|---|---|---|
| High TTL | Low DNS latency, high cache hit rate | Slow failover; IP changes take hours to propagate |
| Low TTL | Fast failover, agile routing | Higher DNS query rate; more upstream resolver load |
| GeoDNS | Reduces latency for global users | DNS provider must support it; adds complexity to failover logic |
| UDP for DNS | Fast, no handshake | No delivery guarantee; packet loss causes silent hangs |

## Common Mistakes
- **Ignoring TTL during deploys.** If you move a service to a new IP, old IPs persist in caches until TTL expires. Always lower TTL a day before a migration.
- **Treating DNS as "just config."** DNS is infrastructure. A misconfigured record or a resolver outage takes down your service.
- **Not pre-resolving in hot paths.** Services that make many outbound calls should resolve hostnames at startup and cache the result internally. Don't pay DNS tax on every request in a loop.
- **Missing DNS latency in traces.** Distributed traces often start at the first HTTP event. DNS happens before that, so it's invisible. Use browser-level waterfall tools (e.g., WebPageTest) to see DNS time.

## Connections
- [[network_communication_tax]] — DNS is line item #1 in the tax bill before a request starts
- [[bgp_and_anycast]] — after DNS resolves the IP, BGP determines the physical path the packet takes
- [[cdn]] — GeoDNS routes users to the nearest CDN edge; CDN providers use anycast for even finer-grained proximity
- [[load_balancers]] — DNS-level routing is Layer 0 load balancing; L4/L7 happen after
- [[latency_numbers]] — DNS adds 1–50ms depending on cache state

## Open Questions
- At what scale does it make sense to run your own recursive resolver rather than relying on 1.1.1.1 or 8.8.8.8?
- DNS-over-HTTPS (DoH) adds TLS overhead to every DNS query. Is the privacy win worth the latency cost in high-performance systems?
- How do health checks integrate with GeoDNS — if a datacenter goes unhealthy, how fast can you update DNS records and how does TTL interact with that window?
