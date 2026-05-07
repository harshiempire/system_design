# Message Queues vs Streams

**One-line summary:** Queues (SQS, RabbitMQ) distribute discrete jobs to exactly one worker; streams (Kafka, Kinesis) are immutable logs that many consumers can read independently and replay.

## Why It Matters
These two tools are constantly conflated because they both "move messages between services." They solve fundamentally different problems. Using the wrong one causes real pain: data loss when you needed replay, wasted infrastructure when a simple queue would do.

## The Core Distinction

### Message Queue (SQS, RabbitMQ)
**Mental model:** Post office. A letter goes in, a worker picks it up, does the job, destroys the letter. Gone.

- Message is intended for **one consumer** (not fan-out)
- Message is **deleted after acknowledgement**
- Delivery guarantee: **at-least-once** (same as Kafka) — not exactly-once. See [[idempotency]].
- Semantics: *"I have a job. Someone please do it. Each worker processes different messages."*
- Multiple workers compete for messages → natural work distribution

**Best for:**
- Image resizing: 1,000 images → 10 workers, each gets ~100 images, no duplicates
- Email sending: each welcome email sent by exactly one worker
- Any task where "done once" matters

---

### Stream (Kafka, AWS Kinesis)
**Mental model:** An infinite scroll of paper (append-only log). Messages are written to the end and **never deleted when read**. Each consumer has an **offset** — a pointer to where it currently is in the log.

- Message is delivered to **all subscribed consumers** independently
- Message is **retained** (not deleted on read)
- Multiple consumer groups all read the full stream at their own pace

**Best for:**
- Fan-out: email service + analytics service + fraud detection all need the same "user signed up" event
- Replayability: analytics code had a bug for 2 weeks → move offset back, recompute. With a queue, those messages are gone.
- High-volume event streams: LinkedIn processes 7 trillion messages/day through Kafka

## Decision Rule

| Situation | Tool |
|---|---|
| Job needs to happen by one worker (not fan-out) | Queue (SQS/RabbitMQ) |
| Multiple services need to observe the same event | Stream (Kafka) |
| You might need to reprocess historical data | Stream (Kafka) |
| Simple background task (resize image, send email) | Queue |
| Audit trail, analytics, logs | Stream (Kafka) |

## Kafka Internals (Why It's Fast)

Most people assume Kafka is fast because of clever networking. It's actually because of hardware physics.

**Sequential IO:** Kafka only ever appends to the end of the log — no random writes, no seeking. Even a spinning HDD can sustain hundreds of MB/s sequentially. Random access is what kills disk throughput. Kafka sidesteps this entirely.

**Zero-copy transfer:** Normally: disk → kernel buffer → app memory → kernel buffer → network card. Kafka uses `sendfile()`: disk (page cache) → network card directly. The Kafka broker process is largely bypassed. (Precise note: the OS and DMA engine are still involved, but unnecessary kernel↔user-space copies are eliminated.)

**Partitions:** A Kafka topic is split into multiple partitions, each living on a different machine. 50 partitions × 50 brokers × 50 consumer instances = massive horizontal scale.

**Ordering guarantee:** Kafka only guarantees order **within a single partition**. If you need all events for a user to be in order, use the user ID as the **partition key** — all their events go to the same partition.

## Trade-offs

**Queues:**
- Simple to reason about
- No replay if messages are consumed and deleted
- One consumer per message

**Streams (Kafka):**
- Operationally complex (brokers, ZooKeeper/KRaft, partition management)
- Ordering only within partition (partition key discipline required)
- Powerful replay and fan-out
- Retention policy management needed (data lives forever until you configure retention)

## Connections
- [[async_systems]] — the broader pattern these tools enable
- [[back_pressure]] — what happens when consumers fall behind
- [[idempotency]] — required for both, because at-least-once delivery is standard
- [[dead_letter_queues]] — parking failed messages in both systems

## Open Questions
- When does Kafka's operational complexity become worth it vs. just using SQS with fan-out via SNS?
- How do you handle Kafka partition rebalancing without losing message ordering guarantees?
- What's the practical difference between Kafka and AWS Kinesis for most use cases?
