---
date: 2026-05-07
source: claude
topics: [cdn, tcp, tls, nginx, keep-alive, nat, http]
wiki_pages: [cdn.md, network_communication_tax.md]
anchor: eksaq.in Postman timing screenshots (fresh=384ms vs cached=215ms)
---

## Prior model (what I thought before)
CDN = file/content cache. Handshake caching was not on the radar.

## Gaps exposed
- "Cached handshake" in Postman means HTTP keep-alive — same open socket being reused, not a CDN thing
- nginx adds `Connection: keep-alive` automatically — not Express/app code
- NAT Gateway silently drops idle TCP connections after ~350s — socket appears open on both ends but packets go nowhere (half-open connection)
- CDN's primary win is terminating TLS close to the user, not caching files

## What made it click (the anchor)
Postman timing on two real eksaq.in requests:
- `cmsdev.eksaq.in` fresh connection: DNS=90ms, TCP=50ms, SSL=37ms, TTFB=201ms → **384ms total**
- `dev.eksaq.in` cached connection: DNS=0, TCP=0, SSL=0, TTFB=201ms → **215ms total**
- 169ms was pure connection setup. Server work (201ms) was identical.

## My mental model now (own words — write this yourself, no copy-paste)


## Open threads
- ChatGPT conversation on same topic — what did it clarify differently? File that delta here.
- WebSockets / gRPC: do they need app-level heartbeats specifically because of NAT (not TCP)?
- eksaq.in TTFB is 201ms — worth profiling what inside ECS is causing it
- DNS at 90ms on GoDaddy — Cloudflare free tier would drop this to ~5ms
