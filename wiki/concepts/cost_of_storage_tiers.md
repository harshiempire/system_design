# Cost of Storage Tiers

**One-line summary:** Storing 1 GB in RAM costs ~100x more than SSD, and SSD costs ~10x more than cold storage — your job is to match the value of the data to the cost of the physics required to store it.

## Why It Matters
At FAANG scale, a 1% efficiency gain in RAM usage isn't clean code — it's $10 million/year saved in the data center. If you don't know the price-per-bit of your architecture, you haven't finished the design.

## How It Works

### The Cost Ladder (approximate)

| Tier | $/GB/month (approx) | Speed | Use case |
|---|---|---|---|
| L1/L2 cache | Built into CPU | Sub-nanosecond | CPU manages this, not you |
| RAM (Redis, Memcached) | $5-10 | ~100 ns | Hot data: accessed 1000s of times/sec |
| SSD (database storage) | $0.10-0.25 | ~100 us | Warm data: regular queries |
| HDD | $0.02-0.05 | ~10 ms | Bulk storage, sequential workloads |
| Cold storage (S3 Glacier) | $0.004-0.01 | Minutes to hours | Archives, compliance, backups |

Each step down is roughly 10x cheaper but 10-1000x slower.

### The Design Question
For every piece of data in your system, ask: **how often is this accessed, and what's the cost if it's slow?**

- User session data accessed on every request → RAM (worth the rent)
- A receipt from 3 years ago → cold storage (keeping it in Redis is renting a Manhattan penthouse to store cardboard boxes)
- Product catalog browsed frequently → SSD with a caching layer for the hot 10%

### Align Value to Physics
A senior/staff engineer's job is to match **business value of the data** to the **physical cost of storing it**:

| Data characteristic | Right tier |
|---|---|
| Hot — accessed 1000+ times/sec | RAM |
| Warm — accessed regularly but tolerates ms latency | SSD |
| Cold — rarely accessed, latency doesn't matter | S3/Glacier |
| Write-heavy, read-rarely (logs, events) | Append-only on cheap disk, batch-process later |

## Trade-offs
- Cheaper storage = slower access = higher latency for users
- Tiered storage adds complexity — you need logic to promote/demote data between tiers
- Over-caching (putting everything in RAM "just in case") wastes money; under-caching kills performance

## Common Mistakes
- **Keeping all data in Redis "just in case."** If only 10% of your data is hot, the other 90% is burning money in RAM for no benefit.
- **Not accounting for replication.** If your Redis cluster has 3 replicas, your effective cost is 3x. That $5/GB becomes $15/GB.
- **Ignoring data lifecycle.** Most data is hot when created and cools over time. If you never move old data to cheaper tiers, your costs grow linearly with time forever.

## Connections
- [[latency_numbers]] — the speed side of each storage tier
- [[memory_hierarchy]] — the hardware reality behind these tiers
- [[caching]] — the mechanism for keeping hot data in expensive/fast tiers
- [[locality_of_reference]] — why tiering works: most accesses hit a small fraction of data

## Open Questions
- How do you automate data tiering? Is it TTL-based, access-count-based, or ML-predicted?
- How does the rise of serverless (pay-per-request) change the cost calculus vs. provisioned infrastructure?
