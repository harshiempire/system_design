# Percentiles and Latency Distributions

**One-line summary:** Averages lie; percentiles tell the truth — P99 is the experience of 1 in every 100 users, and at scale, that's not a rounding error.

## Why It Matters
The mean is a mathematical hallucination. If your dashboard shows a flat 100ms average, you can high-five your team while 10,000 users per hour are experiencing 15-second page loads. This isn't hypothetical — it's how production outages hide in plain sight.

If you want to reason about systems at scale, you have to stop thinking in averages and start thinking in distributions.

## How It Works

### The Problem with the Mean
A room with 99 people earning $50K/year and one person earning $1B/year has an "average income" of ~$10M. That's not useful information about anyone in the room. Latency distributions have the same problem — a small number of very slow requests can skew the mean far above what the typical user experiences, while hiding the pain of the users who are suffering most.

### Percentiles — What They Actually Mean

You measure 1,000 requests. Sort them from fastest to slowest.

| Percentile | What it means |
|---|---|
| **P50** (median) | The middle request. What a typical user experiences. |
| **P95** | 95% of users are faster than this. 5 out of 100 are slower. |
| **P99** | 99% of users are faster than this. 1 out of 100 are slower. |
| **P99.9** | 999 out of 1000 are faster. 1 in 1000 is slower. |

### The Scale Multiplier
This is the key insight that makes P99 non-negotiable at scale:

**At 1 billion requests/day:**
- P99 = 1% slow = **10 million slow experiences per day**
- P99.9 = 0.1% slow = **1 million slow experiences per day**

The rare event becomes the constant event. A P99.9 failure is happening millions of times per day. It's not an outlier — it's a permanent feature of your system.

### Reading a Histogram
When you look at a latency histogram (not a line graph), you're seeing the *shape* of your distribution. Common shapes and what they tell you:

- **Single clean peak** — healthy, most requests cluster around one value
- **Long right tail** — a minority of slow requests; your P99 is far from your P50
- **Bimodal (two humps)** — two separate populations (e.g., cache hits vs. cache misses). The mean sits between the humps, accurately describing neither.

**Rule of thumb:** If your P99 is more than 10x your P50, you have a variance problem, not just a speed problem. They have different causes and different fixes.

## Common Mistakes

- **Alerting on mean latency.** You'll get paged after users are already complaining. Alert on P99 and P99.9.
- **Celebrating a low P50.** If P50 = 10ms and P99 = 2s, your "fast" system is slow for 1 in 100 users. At 1M daily users, that's 10,000 slow experiences per day.
- **"1% isn't that bad."** It depends entirely on your scale. At 10 users/day, sure. At 10M users/day, that's 100,000 people hitting your worst-case path every day.
- **Not tracking P99 separately from P50.** If both move together, it's a system-wide slowdown. If P50 is stable but P99 is rising, it's a tail problem — resource contention, GC pauses, or a hot shard.

## Connections
- [[tail_latency_amplification]] — what happens when P99 compounds across microservices
- [[four_golden_signals]] — latency (tracked as P50/P95/P99) is signal #1
- [[littles_law]] — L = lambda * W; P99 is the "W" that determines your worst-case in-flight requests
- [[hedged_requests]] — the pattern for attacking tail latency without fixing the root cause

## Open Questions
- At what percentile does it make business sense to stop optimizing? Is P99.9 the practical ceiling or does it depend on the product?
- GC pauses (Java, Go) often show up as P99 spikes. Is the right fix GC tuning, or architectural (avoid GC-heavy languages for latency-sensitive paths)?
