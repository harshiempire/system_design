# B-Trees

**One-line summary:** A B-tree is a fat, shallow tree that exploits disk page size — high fan-out means any row in a billion-row table is reachable in 3–4 disk reads.

## Why It Matters
The 1979 paper on B-trees is still the foundation of Postgres, MySQL, SQLite, and even the filesystem on your laptop (HFS+, NTFS, ext4). Understanding why it's designed the way it is — and why it's been unbeatable for reads for 45 years — tells you when to use it and when to reach for something else (see [[lsm_trees]]).

## The Core Problem It Solves
Disks read in **pages**, typically 4KB or 8KB. Even if you want a single byte, you get a full page. This is like a delivery truck — it doesn't matter if it's carrying one envelope or 50 boxes, it still has to drive across town. The CPU wastes nothing; the trip cost is fixed.

A binary tree is maximally bad at this: it has a fan-out of 2. To find a record in 1 billion rows, you'd need log₂(1,000,000,000) ≈ **30 disk trips**. Each trip is a page load (a full truck drive). That's unusably slow.

A B-tree solves this by making each node **fat** — it holds many keys and many child pointers per page, making the tree very shallow.

## How It Works

### Fan-Out and Tree Depth
If each node fits ~500 key-pointer pairs in one disk page:

| Layer | Nodes | Rows reachable |
|---|---|---|
| 1 (root) | 1 | 500 |
| 2 | 500 | 250,000 |
| 3 | 250,000 | 125,000,000 |
| 4 | 125,000,000 | **62,500,000,000** |

**4 disk trips to find any row in a 62-billion-row table.** That's why every SQL database uses a B-tree. The shallow depth directly comes from page-aligned, high fan-out nodes.

### A Read (Guided Descent)
```
SELECT * FROM users WHERE id = 15234;

Trip 1: Load root page. Keys say: id < 5000 → page 12, id 5000-20000 → page 45, ...
        → go to page 45

Trip 2: Load page 45. Keys say: id 15000-16000 → page 102
        → go to page 102

Trip 3: Load page 102. Keys say: id 15234 → page 887 (leaf)
        → go to page 887

Trip 4: Load leaf page 887. Row found. Return.
```

30–40ms total. One specific needle in a billion-row haystack.

### Writes: The Weakness
Updating a row requires:
1. **Find** the leaf page containing the row (3–4 disk reads)
2. **Read** the page into RAM
3. **Modify** the value in RAM
4. **Write** the page back to disk (random write)
5. **fsync** if durability is required

This **read-modify-write** pattern forces random disk I/O on every update. If you have thousands of updates per second spread across the whole tree, the disk head bounces between thousands of different locations. This is mechanically hostile and the primary reason [[write_ahead_log]] exists — WAL serializes these random writes into a sequential log, so you don't pay random write cost on every operation.

### Splits and Rebalancing
When a leaf page fills up, the B-tree splits it into two pages and updates the parent. In the worst case, a split cascades up the tree. This adds write amplification: one logical write → many physical page writes. Databases use locking during splits, which can cause brief contention under high write load.

## B-Tree vs B+ Tree
Most databases use a **B+ tree** variant:
- Only leaf nodes hold actual row data (or pointers to rows)
- Internal nodes hold only keys + child pointers (so they pack more keys per page, increasing fan-out)
- Leaf nodes are linked in a sorted linked list, making **range scans** efficient: `WHERE id BETWEEN 100 AND 500` scans the linked list without re-traversing the tree

When people say "B-tree" in a database context, they almost always mean B+ tree.

## When to Use B-Trees

✅ **Read-heavy workloads** — point lookups and range scans are extremely fast  
✅ **Mixed read/write with low-to-moderate write rates** — a well-indexed Postgres table handles thousands of writes/second comfortably  
✅ **When you need sorted data / range queries** — B+ tree leaf linked list makes range scans O(range size)  
✅ **OLTP databases** — Postgres, MySQL, SQLite all use B-trees as the default index  

❌ **Extremely high write throughput** — random write pattern becomes a bottleneck; consider [[lsm_trees]]  
❌ **Append-only, time-series, or log data** — LSM trees handle sequential append patterns much better  

## Trade-offs

| | B-Tree | LSM Tree |
|---|---|---|
| Read latency | Low (3–4 page reads) | Higher (may check multiple levels) |
| Write throughput | Moderate (random writes) | High (sequential append) |
| Write amplification | Low–moderate | High (during compaction) |
| Space efficiency | Good (in-place updates) | Worse (duplicates until compaction) |
| Range scans | Excellent (linked leaf pages) | Good (but reads multiple SS tables) |

See [[rum_conjecture]] for the formal framework.

## Common Mistakes
- **Creating too many indexes.** Every additional B-tree index on a table means every write must update N trees. For write-heavy tables, this multiplies write amplification.
- **Not understanding that index lookups still cost disk I/O.** An index lookup returns a pointer to the row; fetching the row is another disk read (the "heap access"). For large range scans, this can be slower than a sequential table scan.
- **Ignoring fill factor.** B-tree pages are not filled 100% by default — Postgres leaves ~20% free for future updates without splits. Tuning fill factor for append-only vs. update-heavy tables changes write performance significantly.
- **Assuming in-place updates are "free."** An update that causes a page split may rewrite multiple pages and update parent pointers, creating hidden write amplification.

## Connections
- [[write_ahead_log]] — WAL exists to make B-tree writes efficient by serializing random writes into sequential appends
- [[lsm_trees]] — the alternative: trades read efficiency for write throughput
- [[rum_conjecture]] — the formal framework for B-tree vs. LSM trade-off
- [[sequential_vs_random_io]] — B-tree reads are sequential within a page, but writes are random across the tree
- [[durability_and_fsync]] — every B-tree page write needs fsync for durability; WAL amortizes this cost
- [[latency_numbers]] — 3–4 disk reads at 1–5ms each = 3–20ms total; this is the physics behind the 4-trip guarantee

## Open Questions
- Postgres uses heap storage (row data separate from index). MySQL InnoDB uses a clustered index (row data lives in the B-tree leaf). Which wins for read-heavy OLTP and why?
- At what index count per table does write amplification meaningfully degrade performance? Is there a rule of thumb?
- How do modern NVMe SSDs change the B-tree math? If random reads are only 3x slower than sequential (not 100x), does LSM vs. B-tree matter less?
