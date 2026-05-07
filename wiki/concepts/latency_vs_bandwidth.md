# Latency vs Bandwidth

**One-line summary:** Latency is how long it takes one drop to cross the pipe; bandwidth is how wide the pipe is. They're governed by different physics and you fix them differently.

## Why It Matters
When a system chokes, the first question is: **is the pipe too long (latency) or too narrow (bandwidth)?** If you misdiagnose, you waste money. Buying more bandwidth for a latency problem is like building a wider highway when the problem is the distance to the destination.

## How It Works

### Latency
The time for a single unit of data to travel from point A to point B. Governed by:
- Speed of light in fiber (~200,000 km/s, or ~2/3 the speed of light in vacuum)
- Speed of electrons in copper
- Processing delays at each hop (routers, switches)

You can't make latency faster without **moving the endpoints closer together**. Physics says no.

### Bandwidth
The volume of data that can flow per unit time. Governed by:
- Number of parallel channels (fiber strands, RAM channels)
- Frequency/encoding efficiency

You can always **buy more bandwidth** — add more fiber, upgrade the link. It's an engineering and money problem, not a physics wall.

### The 747 Thought Experiment
Fill a Boeing 747 with 15 petabytes of hard drives. Fly it from New York to London.
- **Latency:** terrible — 8 hours
- **Bandwidth:** massive — if you calculate bits per second, it beats any internet connection on Earth

"Never underestimate the bandwidth of a station wagon full of tapes hurtling down the highway."

## When Each Matters

| System type | Bound by | Why |
|---|---|---|
| High-frequency trading | Latency | Every microsecond is money lost |
| Video streaming (YouTube, Netflix) | Bandwidth | Don't care if first bit takes 200ms, as long as data keeps flowing |
| Real-time gaming | Latency | Player input must feel instant |
| Data warehouse ETL / batch jobs | Bandwidth | Moving terabytes; total transfer time matters |
| Chat/messaging | Latency | Users expect instant delivery |

## The Knee of the Curve: When Bandwidth Kills Latency

As a system approaches capacity, latency and throughput stop being independent — they turn hostile to each other.

**The highway analogy at high utilization:**
- At 10% capacity: more cars, same speed. Throughput up, latency flat. Happy zone.
- At 70-80%: cars are close together. One person brakes → ripple effect → P99 spikes from seconds to minutes.
- At 95%+: queuing delay dominates. Every new request waits in line. Little's Law kicks in: L → ceiling, so W → ∞.

This is the **knee of the curve**. The graph of latency vs. utilization is not linear — it's flat until ~70%, then exponential. The last 10% of capacity is where everything falls apart.

**The operational implication:** This is why well-run systems at FAANG deliberately run at 60-70% capacity. The idle 30% isn't waste — it's the insurance policy that absorbs traffic spikes before they hit the knee. A junior engineer sees underutilized hardware. A senior engineer sees a buffer that keeps P99 flat.

If your autoscaling triggers at 90%, you've already crossed the knee by the time new capacity comes online.

## Trade-offs
- Reducing latency often requires geographic distribution (edge servers, CDNs, multi-region) — which adds operational complexity
- Increasing bandwidth is usually just money — more links, bigger instances
- Some problems are both: a video call needs low latency AND sufficient bandwidth
- Running at low utilization (60-70%) costs money but buys flat P99; running hot saves money but creates a system that collapses under any spike

## Common Mistakes
- **Solving a latency problem with bandwidth.** Adding more network capacity doesn't help if the bottleneck is a 150ms cross-ocean round-trip.
- **Confusing throughput with bandwidth.** Throughput is what you actually achieve; bandwidth is the theoretical max. Throughput is limited by the lesser of latency and bandwidth.
- **Ignoring protocol overhead.** TCP handshakes, TLS negotiation, and HTTP headers eat into your effective bandwidth, especially for small requests where overhead dominates.

## Connections
- [[latency_numbers]] — the raw latency values that set the floor
- [[littles_law]] — connects latency (W) to system capacity (L)
- [[caching]] — caching is a latency optimization (move data closer)
- [[async_systems]] — decoupling is a way to hide latency from the user

## Open Questions
- When designing a global system, at what latency threshold do users perceive "slow"? Is it ~100ms for interactive, ~1s for page loads?
- How does HTTP/2 multiplexing and HTTP/3 (QUIC) change the latency/bandwidth trade-off for web applications?
