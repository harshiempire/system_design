# RUM Conjecture

**One-line summary:** You can optimize a storage system for at most two of three properties — Read overhead, Update overhead, and Memory overhead. Optimizing for two forces the third to be worse.

## Why It Matters
When someone asks "should we use Postgres or Cassandra?" or "should we add this index?" the RUM conjecture is the underlying framework for the answer. Every storage design decision — data structure choice, indexing strategy, compaction policy — is navigating this triangle. Knowing the conjecture prevents you from wishing for a database that's "fast at reads, fast at writes, and space-efficient" — that system cannot exist.

## The Three Properties

- **R (Read overhead):** Extra I/O or processing required to read data. Low R means reads are fast and efficient.
- **U (Update overhead):** Extra I/O or processing required to write/update data. Low U means writes are fast.
- **M (Memory/space overhead):** Extra space required beyond the raw data. Low M means storage is space-efficient.

**The conjecture:** *A data structure cannot simultaneously minimize R, U, and M. Optimizing for two makes the third worse.*

## How It Maps to Real Systems

### B-Tree → Optimizes R + M
- **Low R:** 3–4 page reads for any row in billions. Fast range scans via linked leaves.
- **Low M:** In-place updates mean no duplicate versions. Space usage ≈ data size.
- **High U:** Random writes (read-modify-write per update), split operations, WAL overhead.

Use when: **reads dominate** or **space is constrained** and writes are moderate. (Postgres, MySQL, SQLite)

### LSM Tree → Optimizes R + U (sort of) or U + M (depending on config)
- **Low U:** All writes are sequential appends to MemTable + WAL. No random writes at all.
- **Moderate R:** Bloom filters + sorted SS Tables make reads acceptable, not optimal. Multiple levels to scan.
- **High M:** Obsolete versions accumulate until compaction. Space usage can be 2–3x logical data size.

Use when: **writes dominate** and you can tolerate read overhead and space amplification. (Cassandra, RocksDB, LevelDB)

### Hash Index → Optimizes R + U, sacrifices M
- **Low R:** O(1) point lookups, the fastest possible.
- **Low U:** O(1) writes, no tree rebalancing.
- **High M:** No ordering, no range scans. Needs full scan for any non-exact query. Hash map overhead.

Use when: **only exact-key lookups**, no range queries needed. (Redis key lookup, hash indexes in Postgres)

### Append-Only Log (pure) → Optimizes U + M, sacrifices R
- **Low U:** Just append. Nothing is faster.
- **Low M:** No index overhead, no duplicates beyond what you wrote.
- **High R:** Finding a specific record requires a full scan. O(N).

Use when: **write throughput is everything** and you rarely read individual records (Kafka, audit logs, WAL itself).

## The Triangle Visualized

```
         R (fast reads)
        /\
       /  \
      /    \
B-Tree    Hash
     \    /
      \  /
       \/
    U (fast writes)
    /\
   /  \
LSM   Append-only log
   \  /
    \/
M (space efficient)
```
Every system lives on one of the three edges — close to two vertices, far from the third.

## Practical Decision Framework

Before choosing a data structure or database, answer three questions:

1. **What is my read pattern?** Point lookups, range scans, full scans?
2. **What is my write rate?** 100/s or 100,000/s? Update-in-place or append-only?
3. **What is my space budget?** Constrained (edge device, expensive storage) or unconstrained (cheap cloud storage)?

Then pick the two you need and accept the third will be compromised:

| Priority | Choose | Accept |
|---|---|---|
| Fast reads + space efficient | B-tree (Postgres) | Slower writes |
| Fast writes + space efficient | Append-only log / WAL | Slow reads |
| Fast reads + fast writes | Hash index / in-memory | Space overhead |
| Fast writes + moderate reads | LSM (Cassandra, RocksDB) | Space amplification |

## Common Mistakes
- **"We need a database that's fast at everything."** There isn't one. The question is which two you need.
- **Adding indexes to optimize reads without thinking about U.** Every index is another B-tree. Each write must update all of them. If you have 8 indexes on a table taking 10k writes/second, you're doing 80k B-tree random writes per second.
- **Choosing a database by brand, not by RUM profile.** "Everyone uses Postgres" is not a reason to use Postgres for a write-heavy logging system. Know your write rate; know that Postgres is R+M optimized; make the conscious choice.
- **Ignoring space amplification in LSM systems.** At peak write load before compaction, LSM databases can use 2–3x the expected disk space. Size your storage accordingly.

## Connections
- [[btrees]] — the canonical R+M optimized structure
- [[lsm_trees]] — the canonical U optimized structure; trades M for write throughput
- [[write_ahead_log]] — a pure U+M structure; the foundation under both B-trees and LSM trees
- [[sequential_vs_random_io]] — the physical reason R and U are in tension: fast reads want organized structure (random access); fast writes want sequential appends
- [[durability_and_fsync]] — adding durability (fsync) increases U overhead; the cost of the safety guarantee

## Open Questions
- Does NVMe SSD (where random I/O is only 3–5x slower than sequential, vs. 100x on HDD) change the B-tree vs. LSM trade-off significantly? Is U overhead still meaningful on NVMe?
- In HTAP systems (Hybrid Transactional/Analytical Processing, e.g., TiDB), the system maintains two storage formats — row (B-tree) for OLTP reads and column for OLAP scans. Is this cheating the RUM conjecture, or just picking two different structures for two different query patterns?
- How do in-memory databases (Redis, VoltDB) relate to RUM? If M is "free" (just buy more RAM), do R and U become the only relevant axes?
