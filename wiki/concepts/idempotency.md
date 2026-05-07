# Idempotency

**One-line summary:** An idempotent operation produces the same result whether executed once or 100 times — a non-negotiable requirement in any async system with at-least-once delivery.

## Why It Matters
Most production message queues (including AWS SQS) guarantee **at-least-once delivery**, not exactly-once. This means your consumer will occasionally receive the same message twice. Not if — when. Networks hiccup. Servers restart. Acknowledgements get lost.

The consequences if you're not idempotent:
- Welcome email sent twice: embarrassing
- Credit card charged twice: disaster

## The Root Cause: At-Least-Once Delivery

Why don't queues just guarantee exactly-once?

When a consumer picks up a message and starts processing:
1. Worker crashes before finishing → queue resends (correct behavior)
2. Worker finishes, but network dies before acknowledgement → queue resends the same message to another worker (both workers now process it)
3. Everything works fine

Scenarios 1 and 2 are unavoidable in distributed systems. The queue has to resend because it doesn't know if the work was done. So it keeps resending until it gets an explicit ACK.

## How to Implement Idempotency

**Idempotency key:** Every message carries a unique ID.

Consumer logic:
```
1. Receive message with ID = "msg-abc-123"
2. Check: have I already processed "msg-abc-123"?
   - YES → ACK the queue, return. Do nothing.
   - NO  → do the work, then record "msg-abc-123" as processed in DB, then ACK.
```

The "already processed" check must be atomic with the work (or use the outbox pattern — see [[transactional_outbox_pattern]]).

## Real-World Examples

| Operation | Idempotent? | Why |
|---|---|---|
| Send welcome email | Not by default | Running twice sends two emails |
| Charge credit card $100 | Not by default | Running twice charges $200 |
| Set user's email to "foo@bar.com" | Yes | Setting it twice has same result |
| Increment view counter | Not by default | Running twice increments twice |
| Insert with unique constraint on idempotency key | Yes (with check) | Second insert fails/no-ops gracefully |

## The Broader Principle
Idempotency isn't just a message queue concern:
- HTTP: GET and PUT are idempotent. POST is not.
- Database migrations: should be idempotent (run twice = same state)
- Scheduled jobs: should check "was this already done?" before running

Any time you have retry logic anywhere in your system, the thing being retried needs to be idempotent.

## Connections
- [[async_systems]] — idempotency is required because of at-least-once delivery
- [[transactional_outbox_pattern]] — related: preventing the dual-write problem at the producer side
- [[dead_letter_queues]] — what happens when a message keeps failing even with idempotency

## Open Questions
- How do you handle idempotency when the "already processed" check and the work span multiple databases (distributed transactions)?
- How long do you retain processed idempotency keys? (Storage cost vs. correctness window)
