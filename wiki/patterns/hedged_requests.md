# Hedged Requests

**One-line summary:** Send a duplicate request to a second replica if the first hasn't responded by P95 — you take the first response and cancel the other, reducing tail latency by orders of magnitude at a small throughput cost.

## Why It Matters
You can't always fix the root cause of slow P99 responses. Sometimes a machine runs a background compaction. Sometimes a GC pause hits. Sometimes a network switch blips. These events are probabilistically guaranteed at scale — you cannot optimize them away.

Hedged requests use probability theory to build reliable behavior on top of unreliable components. It's the recognition that in a distributed system, **reliability comes from redundancy, not perfection.**

## How It Works

### The Algorithm
1. Send request to machine A (primary)
2. Start a timer at **P95 latency** of that request type (e.g., 10ms)
3. If A hasn't responded by the timer: send the **same request** to machine B (a replica), without canceling A
4. Take whichever response arrives first
5. Cancel the other in-flight request

### The Math
One service with P99 = 1% slow.

Without hedging: **1% of requests** hit the slow path.

With hedging (waiting until P95 before sending hedge):
- For the user to be slow, **both A and B** must be in their P99 slow zone simultaneously
- Probability = 0.01 × 0.01 = **0.0001** → 100x reduction in tail latency

You traded:
- ~5% extra requests (those that waited until P95 and triggered a hedge)
- For a **100x improvement in P99**

At Google's scale, this trade is almost always worth it.

### Interaction with Fan-Out Systems
This is where hedged requests shine most. In a system that fans out to 1,000 machines to serve a single search query (Google's actual architecture), hedging at the P95 level across all 1,000 machines ensures that the probability of experiencing a slow response collapses to near zero.

Without hedging: 0.99^1000 = 0.00004 chance of all machines being fast → almost guaranteed slow.
With hedging: the probability of both the primary and the hedge being in P99 simultaneously is 10^-4 per machine, compounded across 1,000 machines — the math flips in your favor.

## Trade-offs

| What you gain | What you pay |
|---|---|
| Massive P99 reduction | 5-10% more outbound requests |
| Protection from GC pauses, hardware blips | More load on replicas |
| No code change on slow machines | Requires you to have replicas |

The throughput cost is real but small. The latency gain is large. This is one of the better-ratio trades in distributed systems.

**Important:** This only works when:
1. The operation is **read-only or idempotent** — you cannot hedge a write that isn't idempotent or you'll double-write
2. You have **replicas** to send the hedge to
3. You can **cancel** the losing request (otherwise you're burning resources on both for the full duration)

See [[idempotency]] — hedging writes requires idempotent writes to be safe.

## When to Use It

| Scenario | Good fit? |
|---|---|
| Fan-out reads to many replicas (search index, analytics) | Yes — ideal use case |
| Single DB read with read replicas | Yes |
| Write operations (non-idempotent) | No — dangerous |
| Serial request chains | Limited — helps individual hops but not end-to-end |
| Low-traffic systems with few replicas | Probably overkill |

## Common Mistakes
- **Hedging non-idempotent writes.** If the hedge arrives first and completes, the original request will also complete when it finishes — now you've written twice.
- **Setting the hedge timeout too low.** If you hedge at P50 instead of P95, you're doubling your request load. The hedge timer should be high enough that only true tail requests trigger it.
- **Not canceling the losing request.** If you don't implement cancellation, you're using 2x resources on every request that triggers a hedge. Implement cancellation properly.
- **Treating it as a substitute for root cause analysis.** Hedged requests mask the P99 problem without fixing it. If a machine is consistently slow, it needs to be replaced or debugged — hedging is a safety net, not an excuse to ignore slow nodes.

## Connections
- [[tail_latency_amplification]] — the problem hedged requests solve
- [[percentiles_and_distributions]] — the P95/P99 thresholds that determine when to hedge
- [[idempotency]] — required for safe hedging of writes
- [[four_golden_signals]] — increased traffic from hedging will show up in your traffic signal

## Open Questions
- How does hedging interact with rate limits? If a downstream service is rate-limited per client, hedging could get you rate-limited faster.
- Is there a generalized version of hedging for write operations — something like "speculatively write to both and reconcile"? (This sounds like it leads to CRDTs or multi-leader replication territory.)
