# Dead Letter Queues (DLQ)

**One-line summary:** A DLQ is a parking lot for messages that repeatedly fail processing — prevents one bad message from blocking your entire queue or silently disappearing.

## Why It Matters
In any async system, some messages will fail to process. The naive options are:
1. Retry forever → message blocks the queue, other work piles up
2. Drop it → silent data loss

Both are bad. A DLQ gives you a third option: park it somewhere safe, keep moving, investigate later.

## How It Works

Configure your queue with a **max delivery count** (e.g., 3 retries). If a message fails processing 3 times, the queue moves it to the DLQ automatically instead of retrying.

```
Main Queue → consumer fails → retry 1 → retry 2 → retry 3 → DLQ
```

From the DLQ:
- Alert fires (someone should know about this)
- Engineer investigates: is it a bug in the consumer? Corrupt message? Downstream service down?
- Fix the bug, then replay from DLQ back to the main queue

## Why Messages End Up in the DLQ

- Malformed message (producer bug — unparseable JSON, wrong schema)
- Consumer bug (code throws exception on certain inputs)
- Downstream service unavailable (DB down, third-party API returning 500s)
- Message that's simply impossible to process (references data that doesn't exist)

## Design Principle

> Design for the failure case always. The DLQ is where you catch what slips through everything else.

A system without a DLQ is one where failing messages either loop forever or disappear. Neither is acceptable in a serious production system.

## Connections
- [[async_systems]] — DLQs are part of a complete async system design
- [[back_pressure]] — DLQs are the last resort after back pressure strategies fail
- [[idempotency]] — when replaying from DLQ, consumers must be idempotent

## Open Questions
- How do you monitor DLQ depth without getting alert fatigue?
- What's the right strategy for replaying DLQ messages — full replay, or manual inspection first?
