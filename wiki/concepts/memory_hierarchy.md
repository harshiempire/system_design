# Memory Hierarchy

**One-line summary:** Data has a physical home, and the distance between that home and the CPU is the single biggest factor in how fast your system runs.

## Why It Matters
Every system design decision about caching, databases, and data locality ultimately traces back to this. When you add Redis, deploy a CDN, or design your data model, you're navigating the memory hierarchy. Not understanding it means you're cargo-culting solutions without knowing why they work.

## How It Works

The memory hierarchy is a ladder. Top = fast but tiny. Bottom = slow but huge.

| Level | Latency (real) | Human-scale analogy (1 cycle = 1 sec) | Size |
|---|---|---|---|
| CPU Registers | ~0.3ns | Instant (pen in hand) | Bytes |
| L1 Cache | ~0.5ns | 0.5 seconds | ~32KB |
| L2 Cache | ~3ns | 7 seconds (reach across desk) | ~256KB |
| L3 Cache | ~10ns | 25 seconds (walk to shelf) | ~8MB |
| RAM | ~100ns | 2 minutes (walk to library) | GBs |
| SSD | ~100μs | 4.5 hours (drive to another city) | TBs |
| HDD | ~10ms | 2–5 months | TBs |
| Network (datacenter) | ~150ms | 2.5 years | — |

**The gap between L1 and HDD is 7 orders of magnitude.** That's not a performance difference — it's a different universe.

## The Key Implication
The data you need is almost never in L1 cache. It's on disk or across the network. Every system design technique — caching, indexing, CDNs, replication — is fundamentally an attempt to move data up this ladder closer to where it's needed.

## Trade-offs
- Going up the ladder = faster, but more expensive per GB, volatile (loses data on crash), and smaller capacity
- Going down = persistent, cheap, massive, but painfully slow

## Common Mistakes
- Adding Redis (application-level cache) when the bottleneck is actually network latency — a cache in the wrong city doesn't help
- Thinking SSDs "fixed" the disk problem — SSDs are still 4.5 hours vs RAM's 2 minutes on the human scale

## Connections
- [[caching]] — the technique of moving hot data up the hierarchy
- [[locality_of_reference]] — why this strategy is effective
- [[cdn]] — geographic memory hierarchy (moves data closer to the user, not just the CPU)

## Open Questions
- How do databases like Postgres manage the buffer pool — is it just an application-level L3 cache effectively?
- At what scale does L3 cache behavior matter for application-level decisions?
