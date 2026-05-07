# Back Pressure

**One-line summary:** When consumers can't keep up with producers, back pressure is the signal that tells the producer to slow down — and mishandling it silently breaks your async system.

## Why It Matters
Back pressure is one of the most underappreciated concepts in distributed systems. Adding a message queue doesn't make your system infinitely scalable. It just moves the bottleneck. When the queue fills up, something has to give — and if you haven't thought about this, it will give in the worst possible way.

## The Plumbing Analogy

- Web server = high-pressure fire hose
- Database = kitchen sink
- Connect them directly → sink overflows, system crashes

So you add a tank (message queue) in the middle. The tank buffers the spike.

But: **what if the fire hose keeps running and the tank fills up?**

That's when you need back pressure — the tank signaling the fire hose to slow down.

## Three Strategies

### 1. Drop Messages (Lossy Queue)
When the queue is full, discard incoming messages.

- Sounds terrible. Is actually correct for: logs, metrics, analytics data
- **Never for:** financial transactions, orders, anything where data loss is catastrophic
- Choose based on staleness tolerance — same mental model as cache TTL

### 2. Block the Producer
When the queue is full, the producer thread waits.

**The trap:** You've just made your async system synchronous again. The web server thread is now blocked. The user sees a spinner. You've eliminated the entire benefit of the queue.

This feels like a "safe" fallback but silently kills your architecture. Watch for this pattern in code reviews.

### 3. Dynamic Scaling
When the queue fills up, spin up more consumer instances automatically.

- AWS Lambda auto-scaling, Kubernetes HPA do this
- **The trap:** New consumers suddenly hammer the database. You moved the bottleneck from the queue to the DB. And databases fail less gracefully than queues.

## The Right Mental Model

Every system has a **maximum sustainable throughput**. Design explicitly for what happens when you exceed it. The right answer is almost always:

1. Spin up more consumers (but cap it — protect downstream systems)
2. Use a **Dead Letter Queue (DLQ)** to park messages that repeatedly fail instead of crashing the system or losing them silently
3. Alert when the queue depth crosses a threshold (early warning that you're behind)

## Connections
- [[async_systems]] — back pressure only matters in async systems
- [[message_queues_vs_streams]] — both queues and streams have back pressure dynamics
- [[dead_letter_queues]] — where messages go when everything else fails
- [[caching]] → thundering herd: same failure family. Cache goes cold → DB gets overwhelmed. Queue fills up → DB gets overwhelmed. Both are "the buffer failed, now the thing behind it is exposed to full load."

## Pull vs Push: Kafka vs SQS Back Pressure

**SQS (push model):** AWS can push messages to Lambda functions. AWS controls the rate. Back pressure manifests as Lambda concurrency limits — if you hit the cap, messages queue up. AWS auto-scales, but that auto-scaling can overload your DB (see Dynamic Scaling trap above).

**Kafka (pull model):** Consumers pull messages at their own pace. The consumer controls how many messages it fetches per poll cycle (`max.poll.records`). If a consumer is slow, it just reads less frequently — the broker doesn't push more. This is natural back pressure: the consumer is self-throttling. The lag (how far the consumer is behind the latest offset) is your queue depth equivalent.

Pull model is generally more back-pressure-friendly because the consumer is always in control of its own intake rate.

## Open Questions
- What's the right consumer lag threshold in Kafka to trigger scaling alerts?
- When Kafka consumers are auto-scaled by Kubernetes, what prevents the DB overload trap?
