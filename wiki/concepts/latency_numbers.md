# Latency Numbers Every Programmer Should Know

**One-line summary:** Data has distance. The physical gap between CPU registers and a network round-trip spans 8+ orders of magnitude — your job as a system designer is to minimize that distance.

## Why It Matters
When developers hear "cache," they think "fast." But if you make 50 network round-trips to that cache per request, you're fighting the speed of light — and the speed of light wins. Understanding these numbers is the difference between guessing at architecture and calculating it.

## How It Works

### The Scaled Mental Model (1 CPU cycle = 1 second)

| Operation | Real latency | Human-scale equivalent |
|---|---|---|
| 1 CPU cycle | ~0.3 ns | 1 second |
| L1 cache fetch | ~1 ns | ~4 seconds (notebook on your desk) |
| RAM fetch | ~100 ns | ~100 seconds (walk to a bookshelf) |
| SSD read | ~100 us | 2–6 days |
| HDD seek | ~10 ms | months |
| CA to Netherlands round-trip | ~150 ms | ~15 years |

This is the periodic table of system design. Everything starts here.

### The Core Insight

When you write `await cache.get(key)` inside a loop that runs 100 times, you aren't just "fetching data." You're asking your CPU to wait for **decades** of its perceived life. A local variable and a network call are not the same thing — they are orders of magnitude apart in the physical world.

## Trade-offs

- Moving data closer to the CPU (RAM, L1 cache) costs more money per bit
- The fastest storage (registers, L1) is also the smallest
- You can't beat the speed of light for cross-datacenter calls — you can only move the data closer (CDN, edge, replication)

## Common Mistakes

- **Treating all data access as equal.** A local variable, a Redis call, and a Postgres query are not interchangeable — they differ by 5-7 orders of magnitude.
- **Putting network calls in loops.** 50 cache calls per request is not "using cache." It's 50 round-trips. Batch or restructure.
- **"Cache = fast" without thinking about where the cache lives.** A distributed cache across a network is still a network call. A local in-process cache is RAM-speed.

## Connections
- [[memory_hierarchy]] — the hardware layers these numbers come from
- [[caching]] — the architectural response to these latency gaps
- [[sequential_vs_random_io]] — why access pattern matters as much as access location
- [[latency_vs_bandwidth]] — distance vs. diameter of the pipe
- [[cost_of_storage_tiers]] — the dollar cost of keeping data at each level

## Open Questions
- At what point does batching network calls (fewer round-trips, bigger payloads) stop helping and start hurting? Where's the crossover?
- How do these numbers change with newer hardware (CXL memory, persistent memory like Intel Optane)?
