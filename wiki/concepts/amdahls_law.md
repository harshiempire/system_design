# Amdahl's Law and the Succession of Bottlenecks

**One-line summary:** The serial fraction of a task sets a hard ceiling on parallelization gains — and fixing one bottleneck just exposes the next one.

## Why It Matters
When a system is slow, the instinct is: "add more cores, more machines, parallelize it." Amdahl's Law says: not so fast. If even 5% of your code must run serially — one database lock, one global counter, one leader node — you hit a performance ceiling no amount of hardware can break through. Understanding this law means you stop throwing machines at the wrong problem.

## How It Works

### The Formula

```
Max speedup = 1 / (S + (1-S)/N)
```

Where:
- **S** = the serial fraction (cannot be parallelized)
- **N** = number of parallel processors/workers
- **(1-S)** = the parallelizable fraction

### The Numbers Are Brutal

| Serial fraction (S) | Theoretical max speedup (infinite N) |
|---|---|
| 50% | 2x |
| 25% | 4x |
| 10% | 10x |
| 5% | **20x** |
| 1% | 100x |

If 5% of your system is serial, you can have a million servers and you'll never exceed 20x improvement. Ever. A $10M cluster hits the same ceiling as a $10K cluster once you're past a few hundred nodes.

### What Counts as "Serial"
- A single database write that everything depends on (global counter, leader election, order sequencing)
- A global lock in code (e.g., `synchronized` block in Java, GIL in Python)
- A single coordinator node all workers report to
- A single shard that all hot data lives on

The serial fraction in a distributed system is often not obvious. It hides in "just a quick DB write" or "just one Redis call." At scale, that's the ceiling.

### Real Example
Netflix's video encoding pipeline was highly parallelized across thousands of machines. But the job scheduler was a single process that assigned work to workers. That scheduler was the serial fraction. When they scaled to 10,000 encoders, they didn't get 10,000x throughput — they got the throughput of how fast the scheduler could dispatch work.

## The Succession of Bottlenecks

This is Amdahl's Law in practice, over time. It's also called "whack-a-mole" optimization.

**The pattern:**
1. Profile → find bottleneck → fix it
2. System is faster for a moment
3. The *next* bottleneck is now the ceiling
4. Go to step 1

**Real-world example of the chain:**
1. Slow algorithm → optimize → CPU is now fast
2. Now hitting DB disk I/O limits → add cache → DB is now fast
3. Cache is so fast you're now saturating network bandwidth → upgrade NIC
4. Fast NIC means more threads competing for kernel locks → kernel lock contention
5. Fix kernel contention → now you're back to CPU being the ceiling again

**The key insight:** You're not eliminating bottlenecks. You're *moving* them. The goal of system design is to move the bottleneck to the place that is:
- Cheapest to expand (bandwidth > hardware > architectural rewrites)
- Least likely to cause cascading failures
- Easiest to monitor and predict

> Being bottlenecked by network bandwidth you can buy is better than being bottlenecked by database lock contention that requires a 6-month rewrite.

### The Staff Engineer Diagnostic
Before optimizing, a senior engineer asks:
1. Where is the current bottleneck?
2. If I fix it, where does the bottleneck move?
3. Is the new location better or worse than where we are?

If you can't answer question 2, you're just changing the color of the wall you're about to run into.

## Trade-offs
- Eliminating serial fractions often requires redesigning coordination (e.g., moving from centralized to distributed locking, or from single-leader to leaderless consensus)
- Redesigning coordination is expensive and risky — sometimes the serial bottleneck is the right trade to make for correctness
- More parallelism = more coordination overhead — at some point, the overhead of coordinating workers exceeds the gain from parallelizing them

## Common Mistakes
- **"We'll just add more servers."** If there's a serial bottleneck, more servers don't help. Profile first.
- **Optimizing the fast parts.** Making the 95% parallelizable fraction 10% faster yields almost nothing. Find and shrink the S.
- **Not accounting for coordination overhead.** Adding 100 workers to a task that requires every worker to synchronize after each step can be *slower* than 10 workers.
- **Treating bottleneck removal as a one-time fix.** It's a never-ending succession. Build for continuous profiling, not one-time optimization.

## Connections
- [[tail_latency_amplification]] — similar theme: composition makes performance properties worse, not better
- [[four_golden_signals]] — saturation is the signal that tells you where your current bottleneck is
- [[back_pressure]] — what happens when the serial fraction (consumer) can't keep up with the parallel fraction (producers)
- [[latency_vs_bandwidth]] — knowing whether you're bottlenecked on latency vs bandwidth determines which resource to expand

## Open Questions
- In a distributed database like Cassandra, what's the serial fraction? Is it the coordinator node per query, or something deeper in the consensus layer?
- How does async/non-blocking I/O (Node.js, async Rust) change the serial fraction calculation? It parallelizes I/O wait, but the event loop is still single-threaded.
