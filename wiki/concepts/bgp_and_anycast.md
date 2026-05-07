# BGP and Anycast

**One-line summary:** BGP is the gossip protocol that routes packets across the internet's ~70,000 independent islands — and anycast is the hack that exploits it to move the destination closer to the user.

## Why It Matters
Once DNS resolves an IP, the packet enters the wilderness. There is no Google Maps for packets. The internet is a collection of autonomous systems (ASes) that gossip about which IPs they can reach. You have zero control over which physical path your packets take. Understanding BGP explains why your global users get unpredictable latency, why BGP leaks break the internet, and why CDNs and Cloudflare feel fast: they cheat by owning the destination.

## How BGP Works

### Autonomous Systems
The internet is ~70,000 independent networks called autonomous systems (ASes). Comcast is one AS. Google is another. Your university has one. Each AS is an island with its own routers and IP ranges.

BGP (Border Gateway Protocol) is how these islands tell each other what they know: "If you want to reach these IPs, send the packet to me." This propagates across the internet until every AS has a routing table.

### Trust and Policy Over Performance
BGP is not performance-based — it is **policy-based**. A router with a 50ms path to Netflix and a 200ms path to Netflix will choose the 200ms path if it's cheaper by contract. You literally cannot guarantee your packets take the fast route. This is a first-principles reason why the "public internet" is unreliable for latency-sensitive systems: the incentive structure is business contracts, not milliseconds.

### BGP Leaks — When Gossip Goes Wrong
Every few years, an ISP in a small country accidentally advertises that they have the best path to Google. Suddenly, half the world's traffic tries to funnel through a single fiber-optic cable in a basement. The internet breaks because the gossip was wrong and propagated everywhere before anyone noticed. BGP has no authentication by default — any AS can lie about what it can reach.

This is why large organizations use BGPsec and why anycast was invented.

## Anycast — Cheating the Wilderness

### Unicast vs. Anycast
- **Unicast (normal):** One IP address belongs to one physical machine. If that machine is in Virginia and your user is in Singapore, the packet travels across the Pacific.
- **Anycast:** The same IP address is assigned to many machines in many locations simultaneously. Every datacenter announces "I am 1.1.1.1." BGP routes the packet to whichever physical server is topologically closest to the user.

### Why This Works
BGP's "find the best path" algorithm becomes a proximity shortcut when the same destination IP exists everywhere. A Sydney user's packet enters the BGP wilderness, routers look around, and there's a 1.1.1.1 right there in Sydney — done. The packet never crosses the Pacific.

### What Anycast Is Used For
- **CDN edge servers** — every PoP announces the same IP range; your ISP's routing table does the geo-distribution automatically
- **DNS resolvers** — Cloudflare's 1.1.1.1 and Google's 8.8.8.8 are anycast; they feel fast because the server is nearby
- **DDoS mitigation** — a volumetric attack (e.g., 1 Tbps) against an anycast IP gets absorbed by hundreds of PoPs instead of hitting one server

### Anycast vs. GeoDNS

| | GeoDNS | Anycast |
|---|---|---|
| How it routes | Returns different IPs per query based on source IP | Same IP, BGP routing selects nearest instance |
| Granularity | Resolver's location (usually the ISP) | Router-level, more granular |
| Failover speed | Bounded by DNS TTL (minutes to hours) | Near-instant (BGP reconverges in seconds) |
| Use case | App-level traffic steering, A/B, per-region services | Infrastructure (DNS, CDN, DDoS mitigation) |

## Trade-offs

| Choice | Benefit | Cost |
|---|---|---|
| Anycast | Fast, no DNS TTL penalty, DDoS-resilient | Hard to debug (which PoP did my request hit?); requires BGP infrastructure |
| Unicast | Simple, easy to trace | Distant users always pay the round-trip tax |
| Trusting public BGP | Zero effort | Zero control; packet path determined by business contracts |
| Private backbone (AWS Global Accelerator, Google Cloud) | Controlled, fast, predictable path | $$$; you're paying to own the wilderness |

## Common Mistakes
- **Assuming the public internet is fast enough for global users.** It might be — or a BGP policy might add 200ms. You won't know until you instrument it.
- **Treating anycast as magic.** Anycast routes to the nearest BGP neighbor, not necessarily the server with the lowest load. You still need load balancing *within* the anycast destination.
- **Not monitoring which anycast PoP users are hitting.** In production, add region headers or logging at the edge so you can see which PoP is serving which users. Debugging an anycast issue without this is nearly impossible.

## Connections
- [[dns]] — GeoDNS complements anycast; together they're two layers of geographic routing
- [[cdn]] — CDNs use anycast to route users to the nearest PoP, then serve cached content
- [[network_communication_tax]] — BGP determines how many physical hops the packet takes; more hops = more latency
- [[latency_numbers]] — the speed-of-light floor can't be beaten, but anycast gets you as close to it as possible

## Open Questions
- AWS Global Accelerator uses AWS's private backbone instead of public BGP. At what scale does the cost justify the latency predictability?
- How does BGP reconvergence time (seconds to minutes) affect anycast failover in practice? What's the real window between a PoP going down and traffic rerouting?
- Can you combine anycast with stateful protocols (e.g., WebSockets)? A user mid-connection might get rerouted to a different PoP — how do CDNs handle this?
