# Little's Law

**One-line summary:** L = lambda * W — the number of requests in your system equals the arrival rate times the average processing time. It's a law of physics for software.

## Why It Matters
Little's Law tells you exactly when your system will fall over, and it's not a guess — it's math. If you monitor lambda (arrival rate) and W (latency) and know your system's physical limit for L (in-flight requests), you can predict capacity problems before they happen.

## How It Works

### The Formula
**L = lambda * W**

- **L** = number of requests currently in the system (in-flight)
- **lambda** = arrival rate (requests per second)
- **W** = average time to process one request (latency)

### Example
- Your service processes requests in 1 second (W = 1s)
- You receive 100 requests per second (lambda = 100)
- At any given moment, you have **100 requests in-flight** (L = 100)

### The Death Spiral
Your servers have a physical limit for L — RAM can only hold so many open connections, CPU can only track so many threads. When L hits that ceiling:

1. System starts buffering — a queue forms
2. Queue grows — wait time for the next user increases
3. Increased wait time means W goes up
4. Higher W with same lambda means L goes up further
5. **Positive feedback loop** — the system doesn't slow down gracefully, it collapses

This is why systems don't degrade linearly. They work fine, work fine, work fine, then suddenly fall over. Little's Law explains the cliff.

### What You Can Control
You can't break the law. You can only change the variables:
- **Decrease W** — optimize code, add caching, reduce I/O
- **Increase system capacity for L** — add more servers, increase connection pools, use async processing
- **Reduce lambda** — rate limiting, load shedding, backpressure

## Trade-offs
- Optimizing W (latency) is the highest-leverage move — it reduces L without rejecting traffic
- Adding capacity for L (horizontal scaling) is the easiest move but costs money
- Reducing lambda (shedding load) protects the system but hurts users

## Common Mistakes
- **Only monitoring CPU/memory, not the L-lambda-W relationship.** CPU at 40% doesn't mean you're safe. If W is creeping up while lambda holds steady, you're heading for the cliff.
- **Assuming linear degradation.** "We're at 80% capacity, we have 20% headroom" is wrong. The queue-buildup feedback loop means the last 10% of capacity is where everything breaks.
- **Trying to scale past Little's Law.** If every request takes 1 second and you need to handle 10,000 RPS, you need 10,000 concurrent slots. No clever architecture changes that math.

## Connections
- [[latency_numbers]] — W is determined by these physical constraints
- [[latency_vs_bandwidth]] — Little's Law is about the latency side of the equation
- [[back_pressure]] — the architectural response to L hitting the ceiling
- [[caching]] — the primary tool for reducing W

## Open Questions
- How does Little's Law interact with auto-scaling? If scaling takes 2 minutes to spin up new instances, what happens to L during that window?
- In a microservices chain (A calls B calls C), does Little's Law compound? If each hop adds W, does the overall system L multiply?
