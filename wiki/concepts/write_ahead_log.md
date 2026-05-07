# Write-Ahead Log (WAL)

**One-line summary:** Instead of updating complex data structures directly on every write, append the change to a fast sequential log first — the log is the source of truth, and the main data structure catches up later.

## Why It Matters
Updating a B-tree index directly on every write forces random disk I/O on every operation (see [[btrees]]). At thousands of writes per second, this is fatal for throughput. The WAL is the pattern that makes durable, high-throughput writes possible: pay one sequential fsync per batch instead of one random fsync per write.

## How It Works

### The Core Pattern
1. **Write to the log first** — append the change to a sequential log file. This is fast: disk heads don't move, no searching, just pour bytes.
2. **Acknowledge the write** — once the log entry is fsync'd, tell the client "success." The data is durable even if the main data structure hasn't been updated yet.
3. **Apply to main storage later** — update the actual tables/indexes in the background. If a crash happens, this work hasn't been done yet — but the log has it.
4. **Replay on crash recovery** — on restart, scan the log from the last known-good checkpoint and reapply any entries that didn't make it to the main storage.

### The Chef Analogy
A chef in a busy kitchen doesn't update the inventory book every time they use an egg. Walking to the office to write in the Big Book would take too long. Instead, they scribble "used one egg" on a notepad on the counter. The notepad is the WAL — fast, sequential. At the end of the night, the notepad entries get transferred to the Big Book (the B-tree / main table). If the kitchen burns down mid-service, they can rebuild the inventory from the last known state + the day's notepad entries.

## Properties of the Log

**Sequential writes:** Appending to the end of a file is the fastest disk operation. The OS doesn't need to seek, the disk head doesn't move, and the data flows in one direction. See [[sequential_vs_random_io]].

**The log is the source of truth:** If the main data structure is corrupt or stale, the log has everything needed to reconstruct it. The main structure is just a performance optimization on top of the log.

**fsync efficiency:** Instead of fsyncing after every single row write, a database can accumulate many WAL entries in memory, fsync the entire batch once, and acknowledge all of them. This is called **group commit** — one fsync, hundreds of writes made durable simultaneously.

## Where WAL Appears

| System | WAL Name | Notes |
|---|---|---|
| PostgreSQL | WAL | Replication also streams the WAL to replicas |
| MySQL/InnoDB | Redo Log | Same concept, different name |
| SQLite | WAL mode | Alternative to default journal mode |
| Kafka | Commit log | Kafka is essentially a distributed WAL |
| LSM trees | Write-ahead log | Part of memtable flush pipeline (see [[lsm_trees]]) |
| Etcd / Raft | Raft log | The consensus log IS the WAL |

**Kafka insight:** Kafka is what you get when you make the WAL the primary product. Producers append to the log, consumers read from the log. Everything is sequential. This is why Kafka can handle millions of events per second — it's a WAL by another name.

## WAL and Replication
In Postgres, the WAL is the replication mechanism. The primary sends WAL entries to replicas. Replicas replay them to stay in sync. The WAL is simultaneously the durability mechanism and the change propagation mechanism. This is the [[transactional_outbox_pattern]] at the database level.

## Trade-offs

| | WAL approach | Direct write approach |
|---|---|---|
| Write speed | Fast (sequential append) | Slow (random I/O) |
| Read speed | Unchanged (reads from main structure) | Unchanged |
| Recovery | Replay log from checkpoint | Depends on what was partially written |
| Disk space | Log + main structure (until compaction) | Main structure only |
| Complexity | Log management, checkpointing | Simpler |

## Common Mistakes
- **Assuming WAL guarantees zero data loss.** WAL entries in the OS page cache are still vulnerable. Only entries that have been fsync'd are truly durable. `synchronous_commit = off` in Postgres skips the WAL fsync for speed — you get ~10ms of potential data loss in a crash.
- **Not monitoring WAL size.** If a replica falls far behind, Postgres must retain WAL entries until the replica catches up. A lagging replica can fill your disk with WAL files.
- **Conflating WAL and backup.** WAL is for crash recovery and replication. It's not a substitute for point-in-time backups. WAL will replay corruption faithfully.

## HPC Connection
Your HPC uses RabbitMQ, which persists messages to disk. RabbitMQ uses a WAL-like approach internally (the message journal). When you publish a persistent message, RabbitMQ appends to the journal and fsyncs before ACKing. That's why `delivery_mode=2` messages are slower than transient ones — you're paying the WAL fsync cost.

## Connections
- [[durability_and_fsync]] — WAL makes fsync efficient via group commit; without WAL, you'd fsync per row
- [[btrees]] — WAL exists because direct B-tree updates require random writes; WAL makes them sequential
- [[lsm_trees]] — LSM trees also use a WAL before the memtable flush
- [[sequential_vs_random_io]] — WAL works because sequential append is fast; it exploits disk physics
- [[transactional_outbox_pattern]] — same pattern at the application level: write to log first, process later
- [[async_systems]] — Kafka is a distributed WAL; the durable log is the foundation of async systems

## Open Questions
- PostgreSQL's WAL is also its replication stream. What happens when a replica is so far behind that the primary has already deleted the WAL segments it needs?
- In a cloud database (Aurora, Spanner), where exactly does the WAL live? Is it replicated before or after being written to the local WAL?
- LSM trees have a WAL per memtable. When the memtable flushes to an SS table, can the WAL be discarded? What's the checkpoint mechanism?
