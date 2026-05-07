# LSM Trees (Log-Structured Merge Trees)

**One-line summary:** LSM trees make writes fast by never doing random disk writes — all writes are sequential appends; the cost is paid later during background compaction.

## Why It Matters
B-trees are fast at reads but force random disk writes. For workloads with 10,000+ writes per second (logging systems, time-series databases, event stores), random writes become the bottleneck. LSM trees flip the trade-off: writes are always sequential, reads pay the price. Cassandra, RocksDB, LevelDB, and MongoDB's WiredTiger storage engine all use LSM trees. Knowing when your write pattern needs one vs. a B-tree is a core architecture decision.

## How It Works

### Phase 1: Write to RAM (MemTable)
When data is written, it goes straight into an in-memory sorted data structure called the **MemTable**. Writing to RAM is nanoseconds — no disk involved at all.

To protect against power loss, the write is simultaneously appended to a [[write_ahead_log]] on disk (sequential write, very fast). The WAL is the durability safety net; the MemTable is the performance win.

```
write("user:123, name=Alice")
  → append to WAL (sequential disk write, fast)
  → insert into MemTable (RAM, nanoseconds)
  → return "success" to client
```

### Phase 2: Flush to Disk (SS Table)
When the MemTable hits a size threshold (e.g., 64MB), it is **frozen** and flushed to disk as an **SS Table** (Sorted String Table) — a sorted, immutable file.

**Key property: SS Tables are immutable.** We never modify them. If a user changes their name from Alice to Andre, we don't find the old SS Table and edit it. We write a new entry to the MemTable, which eventually flushes to a new SS Table. The old entry remains until compaction.

### Phase 3: Background Compaction
Over time, many SS Tables accumulate. A background process (the "janitor") periodically **merges** smaller SS Tables into larger ones — like merge sort — discarding superseded and deleted entries.

Benefits of compaction:
- Reclaims space from obsolete versions
- Reduces the number of files a read must scan
- Produces larger, more sequentially readable files

Cost: compaction uses CPU and disk I/O, competing with foreground reads and writes.

## Reading from an LSM Tree

Reading is more complex than in a B-tree:
1. Check the **MemTable** (RAM) — fastest
2. Check recent SS Tables, newest first — disk reads
3. Apply a **Bloom filter** per SS Table to skip files that definitely don't contain the key
4. If none found: key doesn't exist

Without Bloom filters, a read for a missing key would have to scan every SS Table on disk — catastrophically slow. Bloom filters are what make LSM reads viable.

### Bloom Filters
A Bloom filter is a compact probabilistic data structure stored in RAM alongside each SS Table. It can answer one question with certainty:

- **"Is key X definitely NOT in this SS Table?"** → If yes, skip the file entirely.
- **"Might key X be in this SS Table?"** → If yes, do the disk read.

False positives are possible (it says "maybe" when the key isn't there), but false negatives are impossible (it never says "no" when the key is there). See [[bloom_filter]] for internals.

A Bloom filter for a million-key SS Table might be only 1–2MB in RAM — a tiny cost to eliminate thousands of wasted disk reads.

## The Write Path vs. B-Tree Comparison

```
B-Tree write:
  find page (3–4 random reads) → read page → modify in RAM → write page back (random write) → fsync

LSM write:
  append to WAL (sequential) → insert MemTable (RAM) → done
  [later: flush MemTable → SS Table (sequential write)]
```

LSM writes avoid random disk I/O entirely. B-tree writes generate random I/O on every operation. At high write rates, this difference is the bottleneck.

## Write Amplification in LSM Trees

LSM trees reduce random writes but introduce **write amplification** during compaction. A single logical write might eventually be rewritten multiple times as SS Tables are merged at higher and higher levels.

In RocksDB's leveled compaction, write amplification can be 10–30x. This means:
- You write 1GB of data
- The disk actually writes 10–30GB (due to compaction rewrites)

This stresses the disk's wear budget (see [[sequential_vs_random_io]] for SSD write amplification). Counter-intuitively, LSM trees, which avoid random writes, can wear SSDs faster than B-trees due to compaction amplification.

## Compaction Strategies

| Strategy | How | Best for |
|---|---|---|
| Size-tiered | Merge files of similar size | Write-heavy workloads; simple |
| Leveled | Files organized in levels; L0 flushes to L1, L1 to L2, etc. | Read-heavy workloads; better for reads but higher write amplification |
| FIFO | Just delete oldest files when full | Time-series / log data with natural TTL |

RocksDB defaults to leveled. Cassandra defaults to size-tiered. Knowing this helps you tune for your workload.

## When to Use LSM Trees

✅ **Write-heavy workloads** — logging, time-series, event sourcing, click tracking  
✅ **Append-only or insert-only patterns** — new records, not updates  
✅ **When you can tolerate slightly higher read latency** — Bloom filters help but reads are still more expensive than B-tree  
✅ **Large datasets where sequential scan is fine** — analytics on time-ordered data  

❌ **Read-heavy with many point lookups** — B-tree is faster  
❌ **Many updates to existing keys** — triggers high write amplification in compaction  
❌ **When compaction I/O competing with foreground queries is unacceptable** — compaction can cause latency spikes  

## Common Mistakes
- **Ignoring compaction I/O pressure.** Compaction runs in the background but it's not free. On a write-saturated system, compaction and write I/O compete, causing latency spikes. Monitor compaction lag.
- **Treating LSM reads as "cheap."** A read hitting multiple SS Tables is significantly more expensive than a B-tree lookup. For read-heavy workloads with random access patterns, LSM is the wrong choice.
- **Not tuning MemTable size.** A tiny MemTable flushes constantly, creating many small SS Tables and increasing compaction pressure. A large MemTable increases memory pressure. Tune based on write rate.
- **Assuming immutability means no space waste.** Obsolete versions accumulate until compaction. A heavily-updated LSM table can use 2–3x the logical data size until compaction catches up.

## HPC Connection
Your HPC's RabbitMQ workload is write-heavy (tasks being enqueued) with relatively rare reads (task pickup). If you ever needed a persistent event store for the HPC pipeline — storing every task attempt and its result — an LSM-backed store (like Cassandra or RocksDB) would be a natural fit. The append-dominant pattern aligns with LSM physics.

## Connections
- [[btrees]] — the counterpart; choose based on read vs. write dominance
- [[rum_conjecture]] — formal framework for understanding the LSM vs. B-tree trade-off
- [[write_ahead_log]] — LSM trees use a WAL as the durability layer before MemTable flushes
- [[sequential_vs_random_io]] — LSM trees are designed around the physics of sequential writes
- [[bloom_filter]] — makes LSM reads practical by skipping irrelevant SS Tables
- [[durability_and_fsync]] — WAL fsync is the durability event in an LSM write path

## Open Questions
- Cassandra uses size-tiered compaction by default. When does it make sense to switch to leveled compaction, and what's the observable signal that triggers that decision?
- RocksDB is used inside MySQL (MyRocks) for write-heavy workloads. What are the read regression patterns when switching from InnoDB (B-tree) to MyRocks (LSM)?
- Compaction generates I/O bursts that compete with queries. How do production teams schedule or throttle compaction to avoid latency spikes during peak traffic?
