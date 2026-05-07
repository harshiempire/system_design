# Load Balancers (L4 vs L7)

**One-line summary:** L4 is blind and fast — it routes by IP/port without reading the packet; L7 is smart and expensive — it reads the request and routes by content. Use both in layers.

## Why It Matters
"Load balancer" is not a single thing. There are two fundamentally different tools that share the name, and choosing the wrong one (or conflating them) is an architecture mistake. L4 and L7 differ in what they know about the traffic, which determines their speed, their intelligence, and their failure modes. A world-class architecture uses both — each doing only what it's built for.

## L4: Transport Layer (Blind Routing)

### How It Works
L4 operates at the TCP/UDP layer. It sees:
- Source IP + port
- Destination IP + port

It does **not** open the packet. It doesn't know if this is HTTP or gRPC or a WebSocket. It just sees "bytes going from A to B" and forwards them to the next server based on a routing table (round-robin, least connections, etc.).

### Properties
- **Speed:** Millions of requests per second with near-zero latency overhead. No buffering, no parsing.
- **Blind:** Cannot make content-based decisions. Can't route `/api/v2` differently from `/images`.
- **Stateful (for TCP):** Must track which backend a connection belongs to so packets in a TCP stream stay together.
- **DDoS shield:** Because it's fast and doesn't buffer, L4 can absorb volumetric attacks without melting. It's the first line of defense before traffic reaches slower, smarter systems.

### Common Implementations
- Linux kernel's IPVS (used by Kubernetes kube-proxy)
- AWS Network Load Balancer (NLB)
- HAProxy in TCP mode

## L7: Application Layer (Smart Routing)

### How It Works
L7 operates at the HTTP layer. It:
1. **Buffers** the full request (must read headers and sometimes body)
2. **Parses** the request (URL path, HTTP headers, cookies, JWT)
3. **Makes a routing decision** based on content

Only then does it forward to a backend.

### Properties
- **Smart:** Can route `/api/v2` to a Go service and `/images` to S3. Can do A/B testing, canary deployments, sticky sessions.
- **Expensive:** Buffering + parsing costs milliseconds. On high-traffic services, this adds up.
- **Understands HTTP semantics:** Can retry idempotent requests, add headers, do gzip, terminate TLS (though TLS termination often happens at CDN edge first).
- **Single point of inspection:** Centralized place to enforce auth, rate limiting, protocol translation (REST → gRPC). See [[api_gateway]].

### Common Implementations
- nginx, HAProxy in HTTP mode
- AWS Application Load Balancer (ALB)
- Envoy, Traefik

## The Right Architecture: Layer Both

```
Internet traffic
      │
  [L4 Load Balancer]   ← handles raw volume, absorbs DDoS, no parsing overhead
      │
  [L7 Load Balancer]   ← smart routing, sees only filtered traffic
      │
  [API Gateway]        ← auth, rate limiting, protocol translation
      │
  [Services]
```

Don't make your smart routers do the heavy lifting of the dumb routers. L4 filters volume so L7 only processes legitimate traffic. If your L7 is handling DDoS directly, it's burning CPU parsing malicious requests instead of routing real ones.

## Routing Algorithms

| Algorithm | How | Best for |
|---|---|---|
| Round-robin | Distribute evenly in sequence | Stateless services with uniform request cost |
| Least connections | Route to server with fewest open connections | Variable request duration |
| Consistent hashing | Hash on user/session ID, route to same backend | Stateful services, caching (cache locality) |
| Weighted | Send more to higher-capacity servers | Heterogeneous fleet |

## Trade-offs

| | L4 | L7 |
|---|---|---|
| Latency overhead | Near zero | Milliseconds (buffering + parsing) |
| Intelligence | None (IP/port only) | Full HTTP context |
| DDoS resistance | High (handles raw volume) | Low (parsing overhead exploitable) |
| Content routing | No | Yes |
| Observability | IP-level only | Request-level metrics (path, status codes) |

## Common Mistakes
- **Using only L7 for everything.** Your L7 balancer buffers every request, including the bot traffic and DDoS probes. Put an L4 in front.
- **Skipping the load balancer for microservices.** "They're on the same Kubernetes cluster, they'll be fine." Internal service-to-service calls still need load balancing or you'll hammer one pod.
- **Not configuring health checks.** A load balancer that routes to dead backends is worse than no load balancer. Health checks must be defined, not assumed.
- **Sticky sessions at L7 without L4.** If you need session affinity, consistent hashing at L4 is more efficient than cookie-based sticky sessions at L7.
- **Ignoring connection draining.** When a backend goes down, in-flight requests must complete. Without drain timeout configuration, you drop active connections.

## HPC Connection
Your HPC uses RabbitMQ and ECS. The ECS service is effectively an L4-style routing layer (ALB) in front of your worker containers. If you add an API-facing service later, the pattern is: ALB (L4/L7 hybrid) → your service. The same layering principle applies inside ECS: don't put auth logic in every task — centralize it at the load balancer or API gateway layer.

## Connections
- [[cdn]] — CDN edge is effectively an L7 load balancer at global scale; your datacenter L4/L7 come after
- [[api_gateway]] — L7 and API gateways often coexist; LB handles routing, gateway handles auth/rate limiting
- [[network_communication_tax]] — each L4→L7→gateway hop adds small latency; design the chain intentionally
- [[tail_latency_amplification]] — a slow backend that the LB keeps routing to degrades P99; combine health checks with latency-aware routing
- [[back_pressure]] — when all backends are saturated, the LB is where you see the queue forming

## Open Questions
- At what RPS does the L4 → L7 separation become necessary vs. overkill? Is a single ALB sufficient for most systems?
- How does service mesh (Istio sidecar) change this picture? Is the sidecar proxy effectively an L7 LB at the service level?
- Consistent hashing at the LB improves cache locality downstream. How do you handle hot-key problems when one hash bucket gets 10x the traffic?
