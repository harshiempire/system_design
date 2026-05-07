# Asynchronous Systems / Event-Driven Architecture

**One-line summary:** Instead of making the user wait for side effects to finish, publish a fact and return immediately — do the work later.

## Why It Matters
The 30-second spinner problem isn't a UX bug. It's a symptom of **temporal coupling** — the user and the server are locked in a dance, and if any step in the chain is slow, the whole chain stalls. Async design breaks that coupling. It's the difference between a system that crumples under load and one that absorbs it.

## The Mental Model

**Synchronous = phone call.** Both parties must be available at the same moment. If one is busy, communication fails. While you're waiting, you can't do anything else.

**Asynchronous = text message.** You send the message and go back to your life. The recipient reads it when they have capacity. Neither party is blocked.

Mapping to software:
- **Phone call architecture:** Service A makes a REST call to Service B. "Hey B, do this right now." If B is slow or crashes, A is stuck.
- **Text message architecture (event-driven):** Service A publishes a fact ("user signed up") to a message queue and returns success to the user immediately. Services B, C, D pick it up at their own pace.

## The Core Mechanism: The Buffer

In a synchronous system, capacity is fixed:
- 100 threads → 100 concurrent requests → 101st user gets a 504.

In an async system, a message queue acts as a **shock absorber**:
- 10 events/sec produced, 10 emails/sec consumed. Queue empty.
- Reddit hug of death: 1,000 events/sec produced, still 10 emails/sec consumed. Queue fills up, but **no messages lost, no server crashes, every user gets instant success response.**
- Welcome emails are 10 minutes late instead of instant. The system stayed alive.

This is called **load leveling**: trading real-time latency for system stability. Usually a good trade.

## Trade-offs

**Benefits:**
- Decouples producers and consumers in time and scale
- Absorbs traffic spikes without cascading failures
- Allows independent scaling of producers and consumers
- Side effects (email, indexing, notifications) don't slow down the user

**Costs:**
- Two copies of the truth → consistency challenges (see [[idempotency]], [[transactional_outbox_pattern]])
- Hard to debug — a failure spans multiple systems, not one log file
- Eventual consistency is a hard sell to product managers
- Adds infrastructure complexity

## When to Use Async (and When Not To)

**Use async when:**
- The task takes >100-200ms (image processing, PDF generation, video transcoding)
- Third-party API calls where you don't need the result immediately (emails, Stripe webhooks, Slack notifications)
- High-volume data streams where some latency is acceptable (logs, analytics, audit trails)
- Decoupling services that need to evolve independently across teams

**Don't use async when:**
- You can solve it synchronously in <100-200ms
- The user genuinely needs the result before they can proceed
- You'd add a queue just to update a "last seen" timestamp

Premature async is its own form of overengineering.

## Connections
- [[message_queues_vs_streams]] — SQS/RabbitMQ vs Kafka: which tool for which job
- [[back_pressure]] — what happens when consumers can't keep up
- [[idempotency]] — handling duplicate message delivery
- [[transactional_outbox_pattern]] — preventing data loss from dual writes
- [[dead_letter_queues]] — catching persistently failing messages
- [[caching]] — write-back caching is async by another name: accept writes immediately, flush to DB later. Same trade-off, different layer.

## Open Questions
- How do you trace a single user action across multiple async services in production? (referenced as Video 14: distributed tracing)
- How do you communicate expected delivery time to users when you've gone async? (e.g., "your email will arrive within a few minutes")
