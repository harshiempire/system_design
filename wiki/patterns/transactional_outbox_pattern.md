# Transactional Outbox Pattern

**One-line summary:** Write your message to a DB table (not the queue) inside the same transaction as your business data — then a relay process forwards it to the queue asynchronously.

## Why It Matters
This pattern solves one of the most common and subtle bugs in async systems: the **dual-write problem**. Without it, you can silently lose events or create phantom events — both are data corruption.

## The Problem: Dual Write

Consider this signup logic:
```
1. Save user to database
2. Send "user_signed_up" event to Kafka
```

These are two separate operations on two separate systems. They cannot be made atomic together.

**Failure scenario A:** Step 1 succeeds, server crashes before step 2. User exists in DB. No event sent. Email never arrives. Analytics never fire. Downstream services don't know this user exists. **Silent data loss.**

**Failure scenario B (flipped order):** Step 2 succeeds, step 1 fails. Event sent for a user that doesn't exist in the DB. **Phantom event / corrupted state.**

There is no safe ordering of two non-atomic operations.

## The Solution: Transactional Outbox

Instead of writing to the queue directly, write to an **outbox table** in the same DB, in the same transaction as the business data.

```sql
BEGIN TRANSACTION;
  INSERT INTO users (id, email, ...) VALUES (...);
  INSERT INTO outbox (id, event_type, payload, created_at)
    VALUES ('msg-abc-123', 'user_signed_up', '{"user_id": ...}', NOW());
COMMIT;
```

Either both rows commit (user + outbox entry) or neither does. You get full ACID guarantees.

Then a **relay process** (separate background worker or CDC connector) reads the outbox table and forwards messages to Kafka/SQS:
```
1. Read unprocessed rows from outbox table
2. Publish to Kafka
3. Mark row as processed (or delete it)
```

## Trade-offs

**Benefits:**
- Eliminates dual-write problem entirely
- Exactly-once semantics at the producer side (the event either gets published or doesn't, tied to DB commit)
- No distributed transaction needed

**Costs:**
- Extra outbox table to manage
- Need a relay process (can use Debezium CDC, a cron job, or a polling worker)
- Small delay between DB commit and message appearing in the queue (the relay's polling interval)
- Relay process itself becomes infrastructure to maintain

## When to Use

Use it when your business operation (DB write) and the event you publish must succeed or fail together. If it's okay for the event to occasionally not fire (e.g., a low-stakes audit log), the overhead may not be worth it.

## Connections
- [[async_systems]] — the broader pattern this sits within
- [[idempotency]] — the relay should use idempotency keys when publishing, in case it runs twice
- [[message_queues_vs_streams]] — the outbox pattern is tool-agnostic (works with SQS, Kafka, etc.)

## Open Questions
- CDC (Change Data Capture) connectors like Debezium read the DB's write-ahead log rather than polling an outbox table — what are the trade-offs vs. explicit outbox polling?
- How do you handle schema changes to the outbox table without losing messages in flight?
