# Durability and fsync

**One-line summary:** The OS lies about writes — it buffers them in RAM and calls them "done." fsync is the call that forces the truth onto physical hardware, and it's the most expensive operation in software engineering.

## Why It Matters
Every database guarantee you've ever read — "ACID," "durable," "crash-safe" — ultimately reduces to one question: did the bytes actually make it to persistent hardware, or are they still sitting in a RAM buffer that will vanish if the power goes out? Most junior engineers assume "write succeeded" means "data is safe." It doesn't. Understanding the gap between those two things is the foundation of designing reliable systems.

## The OS Lie: Buffered I/O

When your application calls `write()`, the OS does not immediately write to disk. It copies the data into the **page cache** — a region of RAM managed by the kernel — and returns success. The reasoning: disk is slow (see [[latency_numbers]]), and if the OS blocked every write until the disk confirmed it, your computer would feel frozen.

This is called **buffered I/O**. It's great for performance, catastrophic for durability:

```
app:  write("hello") → returns "success"
OS:   data is in page cache (RAM)
disk: has no idea this data exists yet
```

If the power goes out one millisecond after that `write()` returns, your data is gone. It was never on the disk.

## fsync: The Moment of Truth

`fsync()` is the syscall that forces the OS to flush the page cache to physical hardware and **block** until the disk confirms the data is physically stored — magnetic platters aligned, flash cells charged.

```
app:  fsync(fd) → blocks...
OS:   flushes page cache to disk
disk: physically writes, sends hardware ACK
OS:   returns to app
app:  now you can trust it's durable
```

This is the most expensive call in software engineering. On a spinning HDD, fsync can take 10–30ms. On an SSD, 1–5ms. If you call fsync after every single write, you're limited to ~100–1000 writes per second — nowhere near what a modern database needs.

**Key insight:** fsync is where performance goes to die. Every durability guarantee is paid for in fsync latency.

## The Persistence Spectrum

Persistence isn't binary — it's a spectrum of risk vs. speed. Match the level to the value of the data:

| Level | How | Risk | Speed | Example |
|---|---|---|---|---|
| RAM only | Variable in memory | Power cut = gone | Nanoseconds | Session state, computation |
| OS buffered write | `write()` without fsync | OS crash = gone | ~Microseconds | Log tails, metrics |
| fsync'd write | `write()` + `fsync()` | On the metal | Milliseconds | Database WAL, config files |
| 3-replica replicated | Write confirmed on 3 machines | Datacenter fire | 10s–100s ms | Bank transactions, medical records |

Your job as an engineer: look at the data and ask "what is the cost of losing this byte?" A `LIKE` on a post → OS buffer is fine. A `$10,000 transfer` → fsync + three replicas before showing the user a green checkmark.

## Bit Rot: Hardware Is a Suggestion

Even after fsync, data on disk is not forever. The universe is messy:
- **Cosmic rays** — high-energy particles from space can flip a single bit in a flash cell or DRAM chip
- **Charge decay** — flash cells slowly lose charge over years, especially if the drive sits unpowered
- **Silent corruption** — the disk reports a successful read, but the bytes are wrong

This is **silent data corruption** — the most dangerous kind because nothing crashes, your code runs fine, but the data is wrong.

**Defense: checksums.** Every time a serious database or filesystem (ZFS, Postgres, Btrfs) writes a page, it computes a hash of the data and stores it alongside. On read, it recomputes the hash. If they don't match, it knows the disk lied and can raise an error or recover from a replica.

**First principle of hardware reliability: Hardware is a suggestion. Software is the enforcement.** Never trust a disk to store exactly what you wrote. Verify it.

## Distributed Persistence: When One Disk Isn't Enough

At scale, one disk is guaranteed to fail. If you have 10,000 disks in a datacenter, statistics say one is failing right now. The solution: **replication**.

The 2003 Google File System paper made a foundational observation: *component failures are the norm, not the exception.* Google built a system that expects to die every day.

**GFS approach:**
- Files are broken into 64MB chunks
- Each chunk is stored on 3 different machines in 3 different racks
- Why 3? One disk dies → 2 remain. One rack loses power → 1 remains. Still serving reads while repairs happen.

**The consistency problem this creates:**
Three copies of the same data can diverge. Copy 1 says `balance = $100`. Copy 2 says `$100`. Copy 3 says `$50` (update was in flight when the network lagged). Which one is the truth?

This is where persistence becomes a **coordination problem**, not just a disk problem. Consensus algorithms like Raft and Paxos (future video) force the three machines to agree before returning "success" to the client. The cost: latency. Writing to three places is slower than writing to one.

**The ultimate trade-off: fast or forever.** Replication protects against hardware failure at the cost of write latency. The speed of light still applies — if your replicas are in different cities, you're paying 50–100ms minimum per write.

## Common Mistakes
- **Assuming `write()` success means durability.** It means the OS accepted the data. Not the same thing.
- **Calling fsync on every row update.** This is why you batch writes into a WAL (see [[write_ahead_log]]) — you pay one fsync per batch, not one per row.
- **Treating replicas as a backup.** Replication copies bugs and corruption too. Replication ≠ backup. You need both.
- **Not checksumming stored data.** If you're writing raw files without checksums and you care about integrity, you're relying on luck.
- **All-or-nothing durability thinking.** Engineers either skip fsync entirely (fast, fragile) or call it on everything (safe, slow). The right answer is tiered — match durability to data value.

## Connections
- [[write_ahead_log]] — the pattern databases use to make fsync efficient (one fsync per batch, not per write)
- [[btrees]] — B-tree updates require random disk writes; fsync cost is why WAL exists
- [[lsm_trees]] — LSM trees minimize random writes, which reduces how often you need fsync
- [[sequential_vs_random_io]] — sequential writes (like WAL appends) amortize fsync cost better than random writes
- [[caching]] — OS page cache is a write-back cache; write-back has the same durability risk as buffered I/O
- [[latency_numbers]] — fsync latency in context with everything else

## Open Questions
- PostgreSQL's `synchronous_commit = off` disables fsync per transaction for a latency win. What's the actual data loss window and when is this a reasonable trade?
- How does ZFS's copy-on-write + checksum model compare to Postgres's WAL + fsync for integrity guarantees?
- In cloud environments (EBS, GCS Persistent Disk), does `fsync` behave the same as on bare metal, or does the virtual storage layer add another buffering layer?
