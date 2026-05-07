# Sequential vs Random I/O

**One-line summary:** Hardware loves reading data in order and hates jumping around — this single physical fact dictates why databases like Cassandra and RocksDB are designed the way they are.

## Why It Matters
This is "mechanical sympathy" — Jackie Stewart's idea that you don't need to be an engineer, but you must understand how the machine works. If you understand sequential vs random I/O, you stop choosing databases because they're trendy and start choosing them because you know what your hardware loves.

## How It Works

### HDD (Spinning Disk)
A physical read head must move to the right track (seek) and wait for the right sector to spin under it (rotational latency). Sequential reads keep the head in place — data flows continuously. Random reads force the head to jump constantly — like skipping to a different song on a vinyl record every 2 seconds.

- Sequential read: ~100-200 MB/s
- Random read: ~1-2 MB/s (100x slower)

### SSD (Solid State)
No moving parts, but the gap still exists. SSDs read in pages (4KB-16KB). Sequential access aligns with the internal block structure. Random access causes read amplification (reading a full page to get a few bytes).

- Sequential read: ~500-3500 MB/s
- Random read: ~50-200 MB/s (still 10-20x slower)

#### SSD Internals: Write Amplification and the FTL
SSDs are stranger than most engineers realize. Flash cells (NAND) have an asymmetry: you can **read and write in small pages** (~4–8KB) but you can only **erase in large blocks** (~2MB). You cannot overwrite a cell — you must erase it first, and erase only works at the block level.

This creates **write amplification**: to change one byte in the middle of a 2MB block, the SSD must:
1. Read the entire 2MB block into RAM
2. Modify the byte in RAM
3. Erase the entire 2MB block on disk
4. Write the modified 2MB back

You wanted to write 1 byte; the hardware wrote 2MB. At scale, write amplification can make SSDs dramatically slower than their spec sheet suggests.

To hide this, every SSD has a **Flash Translation Layer (FTL)** — a small embedded computer with its own CPU and RAM. The FTL:
- Maintains a mapping table (logical address → physical cell location)
- Constantly moves data in the background (**wear leveling**) to spread writes evenly across cells
- Runs **garbage collection** to consolidate live data and free up clean blocks

Flash cells also have a finite lifespan — typically 1,000–100,000 program-erase cycles depending on the NAND type. The FTL extends SSD life by ensuring no single cell gets reused thousands of times before others.

**Why this matters for system design:**
- SSDs get slower as they fill up — fewer clean blocks → more read-modify-erase-write cycles
- Sequential writes still win on SSDs: writing clean blocks avoids triggering garbage collection
- Databases that do many small random writes (like B-tree in-place updates) stress the FTL and accelerate wear

### The Architectural Consequence

This is why **LSM trees** (used in Cassandra, RocksDB, LevelDB) are fast for writes. They turn random writes into sequential writes by appending everything to the end of a file (a write-ahead log), then sorting in the background. They're mechanically sympathetic.

B-trees (used in Postgres, MySQL) do in-place updates — random I/O on writes, but optimized for reads. The choice between them is a trade-off rooted in physics, not preference.

## Trade-offs

| | Sequential-optimized (LSM) | Random-optimized (B-tree) |
|---|---|---|
| Writes | Fast (append-only) | Slower (in-place update) |
| Reads | Slower (may check multiple levels) | Fast (single tree traversal) |
| Space | Higher (duplicates until compaction) | Lower (in-place) |

You're always trading read complexity for write throughput, or vice versa. The hardware forces the choice.

## Common Mistakes
- **Assuming SSDs eliminate the sequential/random gap.** They shrink it, they don't eliminate it. 10-20x difference still matters at scale.
- **Choosing a database without understanding its I/O pattern.** If your workload is 95% writes, an LSM-backed store (Cassandra) will outperform a B-tree store (Postgres) — not because Cassandra is "better," but because it aligns with the physics.
- **Ignoring the OS page cache.** The kernel caches recently-read file pages in RAM. Sequential access patterns play well with page cache prefetching; random access defeats it.

## Connections
- [[latency_numbers]] — the raw numbers behind why this matters
- [[memory_hierarchy]] — where sequential/random I/O sits in the storage stack
- [[caching]] — caching is partly a response to random I/O being expensive
- [[btrees]] — B-tree in-place updates are random writes; the FTL pays the amplification cost
- [[lsm_trees]] — LSM trees avoid random writes entirely, exploiting sequential append physics
- [[write_ahead_log]] — WAL converts random B-tree writes into sequential appends
- [[rum_conjecture]] — the formal framework explaining why B-tree (fast reads) and LSM (fast writes) are different tools
- [[durability_and_fsync]] — fsync cost is directly tied to I/O pattern; sequential WAL fsyncs are cheaper than random B-tree fsyncs

## Open Questions
- How does compaction in LSM trees affect read latency under sustained write-heavy load? Is there a point where compaction can't keep up?
- With modern NVMe SSDs closing the sequential/random gap further, does the LSM vs B-tree trade-off shift?
- At what point does FTL write amplification become observable in production metrics? What disk utilization signals should trigger concern?
