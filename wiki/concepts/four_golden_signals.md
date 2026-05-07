# Four Golden Signals

**One-line summary:** Latency, traffic, errors, and saturation — monitor these four and you have a high-resolution window into the physics of your system before users feel the pain.

## Why It Matters
You can't fix what you can't see. Most engineers alert on symptoms — "site is slow" or "error rate spiked." The four golden signals give you a framework for seeing the cause *before* the symptom shows up. Saturation, in particular, is a leading indicator — it tells you you're about to hit a cliff before you fall off it.

This framework is from Google's SRE book. It's how Google monitors production systems. The value isn't that the signals are magic — it's that together they cover the entire space of "why is the system misbehaving."

## The Four Signals

### 1. Latency
How long it takes to serve a request.

**Critical rule:** Always track **P50, P95, and P99 separately**, never just the mean.

| Pattern | Diagnosis |
|---|---|
| P50 rising, P99 rising together | System-wide slowdown — something upstream is slow for everyone |
| P50 stable, P99 rising | Tail problem — resource contention, GC pauses, a hot shard |
| P99 spiking at regular intervals | Almost certainly GC pauses or a scheduled job causing contention |

Also: track **error latency** separately from **success latency**. Errors that fail fast look great in your latency graph but hide a real problem.

---

### 2. Traffic
How much demand is on the system — requests per second, queries per second, writes per second.

This is **lambda** from [[littles_law]]. Use it to:
- Set capacity planning baselines ("we handle 10K RPS at 60% CPU — at 15K RPS we'll be at 90%")
- Catch unexpected traffic patterns (bot attacks, viral events, misconfigured clients hammering an endpoint)
- Contextualize everything else — a 50ms P99 at 100 RPS is not the same problem as at 100K RPS

---

### 3. Errors
The rate of requests that fail.

**Staff-level rule: always measure error rate as a percentage of traffic, not an absolute count.**

| What you see | What it might actually mean |
|---|---|
| Error count stays flat, traffic drops | Error rate is *skyrocketing* — the system is so broken users can't even reach it to trigger errors |
| Error count rises, traffic rises proportionally | Error rate is stable — likely just more load, not a new bug |
| Error count rises, traffic is flat | Something broke — this is the one everyone catches |

Track errors by type (4xx vs 5xx, timeout vs connection refused vs logic error). The type tells you where to look.

---

### 4. Saturation
How full your most constrained resource is.

**This is the leading indicator.** By the time latency explodes, you've already missed the window to prevent the outage. Saturation tells you you're approaching the cliff before you fall off it.

The knee of the curve (from [[latency_vs_bandwidth]]) means that going from 70% to 90% saturation doesn't linearly increase latency — it causes exponential queue buildup. Saturation monitoring is watching the fuel gauge, not waiting for the engine to stop.

**What to measure:**
- CPU utilization (but this alone isn't enough)
- Memory usage
- Database connection pool slots in use
- Thread pool exhaustion
- Message queue depth (from [[back_pressure]])
- Open file descriptors
- Network bandwidth utilization

The key question: **what is your most constrained resource right now?** That's what you watch. It changes as your system evolves.

**Example diagnostic:** "We are at 85% saturation on our database connection pool. At current growth, we hit 100% in 2 weeks. At 100%, our P99 will increase by 500% due to queue buildup. We need to either add read replicas or implement connection pooling at the app layer before then."

That's not a response to an incident. That's prevention.

---

## Why These Four and Not More

| What you want to know | Which signal tells you |
|---|---|
| Are users having a slow experience? | Latency (P99) |
| How loaded is the system? | Traffic (lambda) |
| Are things actually failing? | Errors |
| Are we about to hit a wall? | Saturation |

Any system misbehavior falls into one of these four categories. If something is wrong and all four look fine, you're measuring the wrong resources.

## Connections
- [[percentiles_and_distributions]] — the right way to measure the latency signal
- [[littles_law]] — traffic (lambda) + latency (W) → in-flight requests (L) → saturation
- [[tail_latency_amplification]] — P99 tracking catches amplification before users notice
- [[back_pressure]] — queue depth is a saturation signal
- [[amdahls_law]] — saturation reveals which resource is the current bottleneck

## Open Questions
- How do you set meaningful saturation thresholds when the "knee of the curve" varies by resource type? CPU at 80% behaves differently than a connection pool at 80%.
- In a serverless architecture (Lambda, Cloud Run), what does saturation even mean when the platform auto-scales? Is it concurrency limits, cold start rate, or something else?
