# CDN (Content Delivery Network)

**One-line summary:** A CDN doesn't just cache files — its deeper purpose is to terminate connections close to the user, caching the handshake itself so your global users never pay the full round-trip tax.

## Why It Matters
Without a CDN, a user in Sydney connecting to your Virginia server pays 150ms just to say hello — TCP handshake (150ms RTT) + TLS handshake (300ms RTT) = ~450ms before a single byte of your response. A CDN puts a server in Sydney. The user does the handshake in 10ms. The CDN then uses a *pre-warmed persistent connection* to talk to Virginia. You've not just cached content — you've cached the connection setup cost. This is the primary architectural win; content caching is secondary.

## How It Works

### TLS Termination at the Edge
The CDN edge server is the user's TLS endpoint. Your user's browser:
1. Connects to the Sydney PoP (10ms RTT)
2. Does TLS handshake (20ms round trip locally)
3. Sends the HTTP request

The Sydney PoP has a persistent, warm TCP+TLS connection to the Virginia origin that was established once and kept alive. Origin requests cost nothing in new handshake overhead. The user's 450ms penalty becomes ~30ms.

If you're not terminating TLS at the edge, you are taxing your global users before they've hit your first line of code.

### Anycast — Routing Users to the Nearest PoP
CDN providers (Cloudflare, Fastly, AWS CloudFront) announce the same IP range from hundreds of Points of Presence (PoPs) worldwide using anycast. BGP automatically routes users to the nearest PoP — no DNS magic needed for the routing itself. See [[bgp_and_anycast]].

### Content Caching
Once the connection is terminated, the edge server checks its cache:
- **Cache hit:** Serves the response from local storage. Origin never sees the request.
- **Cache miss:** Forwards the request to origin, caches the response, returns it to the user.

Cache control is via HTTP headers (`Cache-Control`, `ETag`, `Last-Modified`). Your origin controls what gets cached and for how long via these headers.

### What the CDN Actually Caches
- **Static assets:** JS bundles, CSS, images, fonts — long TTL, high cache hit rate
- **API responses:** Short TTL or stale-while-revalidate — reduces origin load for repeated queries
- **The TLS session / TCP connection:** Always cached; this is the most important thing

## Trade-offs

| | With CDN | Without CDN |
|---|---|---|
| Global user latency | 10–30ms (local PoP) | 50–300ms (origin RTT) |
| Handshake cost | Paid once per PoP session | Paid per user per connection |
| Cache staleness | Possible (depends on TTL) | Never stale (always fresh from origin) |
| Origin traffic | Reduced (cache hits bypass origin) | Full traffic hits origin |
| Cost | CDN bandwidth fees | Lower infra cost but worse UX |
| Complexity | Cache invalidation, origin shields | Simple, single origin |

## WAF at the Edge
Modern CDNs include a Web Application Firewall (WAF). The WAF does deep packet inspection (DPI): it reads the request payload and matches against signatures for SQL injection, XSS, malformed tokens, etc.

**Key first-principles insight:** WAF rules have a latency tax. Every regex the WAF runs is a CPU cycle. 2,000 rules on a 1MB JSON payload can add 40ms — more than any database query optimization could save. Fix: push WAF rules to edge hardware so clean traffic flows through your main path unburdened. If you're paying for WAF processing inside your datacenter, you're doing it wrong.

## Origin Shield
A CDN can have a two-tier cache: the edge PoP closest to the user, and a central "origin shield" PoP closer to your datacenter. Cache misses from edge PoPs hit the origin shield first, not the origin directly. This collapses thousands of parallel cache misses (a "thundering herd" on cache flush) into a single origin request.

## Cache Invalidation
The hardest problem in CDN land. Options:
- **TTL expiry:** Simple, eventual. Stale content lives until TTL runs out.
- **Purge API:** Instant, targeted. Most CDNs provide a purge endpoint. Hit it on deploy.
- **Surrogate keys (cache tags):** Tag responses with keys, purge all responses with a given tag at once. Powerful for complex invalidation (e.g., "purge everything for user 123").
- **Stale-while-revalidate:** Serve stale while fetching fresh in background. Eliminates the latency of a cache miss from the user's perspective.

## Common Mistakes
- **Thinking CDN = file cache.** The TLS termination and connection caching is the bigger win, especially for API-heavy SPAs.
- **Not setting Cache-Control headers.** Without them, CDNs apply default TTLs (often very short or zero). You're using a CDN but not actually caching anything.
- **Cache-busting on every deploy without purging.** If you rename bundles on deploy (e.g., `app.abc123.js`) old URLs are automatically invalidated. But API responses or HTML files need explicit purging.
- **Ignoring WAF latency.** A misconfigured WAF with too many rules on large request bodies adds more latency than it saves.
- **Putting sensitive data in CDN-cached responses.** `Cache-Control: private` exists for a reason. Public CDN nodes should never cache per-user data.

## Connections
- [[dns]] — GeoDNS routes users to the CDN; CDN uses anycast for finer-grained proximity
- [[bgp_and_anycast]] — CDNs are the primary consumer of anycast
- [[network_communication_tax]] — CDN eliminates the TLS + TCP handshake tax for global users
- [[caching]] — CDN is the outermost caching tier; same invalidation challenges apply
- [[load_balancers]] — CDN edges do L7 routing before traffic ever hits your load balancers
- [[api_gateway]] — CDN terminates the connection; API gateway handles auth and routing after

## Sessions
- [[2026-05-07_cdn_tcp_tls_nginx]] — Claude — TLS termination vs file caching distinction; Postman timing proof (384ms vs 215ms)
- [[2026-05-07_chatgpt_nginx_keepalive_tcp]] — ChatGPT — Two keep-alive pools (client↔nginx vs nginx↔upstream); live nginx config confirmed

## Open Questions
- At what global user percentage does a CDN become mandatory vs. optional? Is 10% international users enough to justify the complexity?
- How do CDNs handle WebSockets or gRPC streaming — protocols that require long-lived connections? Do the same latency benefits apply?
- Origin shield reduces thundering herd but adds a network hop. What's the break-even point on cache hit rate where origin shield is a net win?
