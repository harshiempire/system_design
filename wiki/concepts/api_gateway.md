# API Gateway

**One-line summary:** The API gateway is the lobby of your application — it handles authentication, rate limiting, and protocol translation in one place so your services never see a request they shouldn't process.

## Why It Matters
Junior engineers put auth logic inside every service. This seems fine at first — just an `if user_authenticated` check — but it's a security risk: if a malformed JWT or a billion-laughs attack reaches your Python service, your Python service crashes trying to parse it. The gateway is a shield. Written in high-performance C++ or Rust (Envoy, Kong, nginx), it can reject malformed requests before they touch your memory-hungry application code. It also creates a single enforcement point — auth policy changes once, everywhere.

## What Goes in the Gateway

### 1. Authentication
Verify JWTs, API keys, OAuth tokens before any request reaches a service. The service trusts that if a request arrived, it's already authenticated. No defensive checks needed inside business logic.

### 2. Rate Limiting
Has this user sent 500 requests in the last second? Kill it here, not inside the service. The gateway can apply limits by user, IP, API key, or endpoint. Services never see traffic above their designed capacity.

### 3. Protocol Translation
External clients speak REST/JSON. Internal services might speak gRPC (binary Protobuf). The gateway translates between them:
- Incoming: `POST /users` with JSON body
- Outgoing: gRPC `CreateUser` call with Protobuf

This keeps your internal services free to use efficient protocols without forcing every client to support them.

### 4. Request/Response Transformation
- Add or strip headers
- Inject tracing IDs (correlation IDs) for distributed tracing
- Normalize API versions (route `/api/v1/users` and `/api/v2/users` to different service versions)

### 5. TLS Termination (if not done at CDN edge)
Decrypt HTTPS at the gateway. Traffic inside the datacenter travels over plain TCP between trusted services. See [[cdn]] for why TLS termination at the edge is usually preferred.

## Why Move Logic to the Gateway

### The Security Shield
A billion-laughs attack sends a small XML payload that expands to gigabytes when parsed. If your Node.js service tries to parse it, the process runs out of memory and crashes. The gateway — running in C++/Rust — can detect the malformed payload structure before memory allocation and drop it with a 400. Your service never sees it.

Same principle applies to: oversized payloads, malformed JWTs, request flooding, and malformed protocol headers.

### The Cost of In-Service Auth
If auth lives in each service:
- Logic is duplicated across 10 services
- A policy change (e.g., "revoke this token type") requires 10 deploys
- A bug in auth logic is a potential security hole in 10 places
- Each service wastes CPU on parsing and validating credentials

Gateway centralizes all of this. Services are simpler and smaller.

## Common Implementations

| Tool | Language | Best for |
|---|---|---|
| Envoy | C++ | Service mesh integration, high performance, Kubernetes-native |
| Kong | Lua/Go | Plugin ecosystem, ease of configuration |
| nginx | C | High throughput, battle-tested, less dynamic config |
| AWS API Gateway | Managed | Zero-ops for AWS-native stacks; limited customization |
| Traefik | Go | Kubernetes ingress, auto-config from container labels |

## Gateway vs. Load Balancer

These often get conflated. They're different layers:

| | Load Balancer | API Gateway |
|---|---|---|
| Operates at | L4 (IP/port) or L7 (HTTP) | L7 (HTTP application layer) |
| Primary job | Distribute traffic across backends | Enforce policies before reaching backends |
| Knows about | Connections, health | Auth tokens, rate limits, API versions |
| Position in stack | Before API Gateway | After load balancer |

In practice, they often coexist: L4 LB → L7 LB → API Gateway → services. Some tools (like Envoy) blur the line.

## Trade-offs

| | Centralized Gateway | Distributed (in-service) |
|---|---|---|
| Auth changes | One deploy | N service deploys |
| Failure blast radius | Gateway outage = all traffic down | Auth bug in one service = one service down |
| Performance | One hop before service | Zero extra hop |
| Testing | Gateway policies tested once | Auth logic tested in every service |

Gateway is a single point of failure — it must be highly available and horizontally scaled. This is not optional.

## Common Mistakes
- **Auth logic in application code.** Even if you have a gateway, putting redundant auth inside services is wasteful. Decide: gateway enforces auth, services trust it.
- **Not rate-limiting at the gateway.** Rate limiting inside the service means the request has already consumed network + parse overhead. The gateway should kill it earlier.
- **Using AWS API Gateway for high-throughput APIs.** AWS API Gateway has cold-start latency, lower throughput limits, and per-request pricing. At high RPS, self-managed Envoy/Kong is cheaper and faster.
- **Forgetting to pass auth context downstream.** After verifying the JWT at the gateway, pass the decoded user ID / claims in a header (e.g., `X-User-Id`) so services don't need to re-decode the token.
- **Building business logic into the gateway.** The gateway is infrastructure. It should enforce policies, not implement features. If you catch yourself writing business rules in a gateway plugin, that logic belongs in a service.

## HPC Connection
In your HPC, each ECS task probably handles its own auth checks today. As the system grows, moving auth (JWT validation, user context injection) to a gateway layer would mean simpler task code and a single place to update auth policy. Envoy as a sidecar is the Kubernetes-native way; for ECS, AWS API Gateway or a dedicated nginx task in front of your service is the equivalent.

## Connections
- [[load_balancers]] — L4/L7 load balancers sit before the gateway; understand the full chain
- [[cdn]] — CDN terminates TLS at the edge; gateway handles app-level auth after
- [[dns]] — request reaches gateway only after DNS + BGP + edge; gateway is the last infrastructure layer before your code
- [[idempotency]] — gateway is a good place to enforce idempotency keys on POST requests
- [[back_pressure]] — rate limiting at the gateway is one form of back pressure — shedding load before it enters the system
- [[network_communication_tax]] — each infrastructure layer (LB → gateway → service) adds a hop; design the chain to minimize hops

## Open Questions
- How do you test gateway configuration changes safely? Shadow traffic? Canary percentage on the gateway itself?
- At what point does a gateway become a monolith? If the gateway has 200 plugins and custom routing logic, it has the same complexity problem as a microservice.
- Service mesh (Istio) puts an Envoy sidecar next to every service. Does that make a standalone API gateway redundant, or do they serve different roles?
