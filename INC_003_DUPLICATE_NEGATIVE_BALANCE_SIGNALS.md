---
incident_id: INC-003
component: Distributor
category: duplicate_event
severity: medium
status: resolved_example
auto_resolution: conditional
systems_involved:
  - Account Balance Source
  - Distributor
  - Care Event Hub
tags:
  - duplicate-signal
  - idempotency
  - replay
  - retry
---

# INC-003 — Duplicate negative-balance signals for the same account event

## Summary
Care Event Hub receives more than one signal for what appears to be the same negative-balance triggering event.

## Expected behaviour
A single qualifying source event should result in one logical signal. Retries, redelivery and recovery processing must not create duplicate business events. The exact uniqueness key must follow the system's approved event contract.

## Symptoms and detection
- Multiple signals reference the same account and apparently the same balance update.
- Care Event Hub reports duplicate event or repeated notification activity.
- Distributor logs show repeated processing or delivery attempts.
- Duplicate records may have different delivery-attempt identifiers but share a source event reference.

## Example log pattern
```text
2026-11-20T12:05:41Z INFO  SignalCreated signalRef=SIG-78001 sourceEventRef=EVT-33019
2026-11-20T12:05:43Z WARN  EventRedelivered sourceEventRef=EVT-33019 deliveryAttempt=2
2026-11-20T12:05:44Z INFO  SignalCreated signalRef=SIG-78002 sourceEventRef=EVT-33019
```

This is synthetic example data. The pattern illustrates a possible duplicate; it does not establish that every redelivery is a defect.

## Possible root causes
1. The Distributor processes the same source event more than once.
2. A retry or replay path creates a new signal instead of reusing the original logical event identity.
3. The idempotency key is missing, inconsistent or incorrectly scoped.
4. A processing timeout occurs after signal creation but before the completion state is persisted.
5. Concurrent workers process the same event without an effective duplicate guard.
6. The source system legitimately emits separate events that look similar; the apparent duplicate may not be a true duplicate.

## Diagnostic procedure
1. Collect all signal references, source event references, account references and timestamps.
2. Compare the source event identifiers and approved idempotency keys; do not rely on account number and timestamp alone.
3. Check whether the source emitted one event or multiple distinct events.
4. Review Distributor processing history, retry/replay records and state transitions.
5. Check whether concurrent workers handled the same event.
6. Compare Care Event Hub receipt records and determine whether duplicates were accepted or merely attempted.
7. Review recent changes to retry logic, event identity generation, persistence or concurrency settings.

## Resolution guidance
- **Same source event processed more than once:** correct the duplicate-processing or idempotency defect through the approved change process.
- **Replay generated a new logical identity:** use the supported replay mechanism that preserves the original event identity.
- **Concurrent processing race:** apply the approved concurrency or deduplication control and verify it under test.
- **Distinct legitimate source events:** do not suppress them solely because they concern the same account. Confirm business semantics with the event owner.
- **Duplicates already delivered:** follow the Care Event Hub/business team's duplicate-handling procedure. Do not delete or reverse downstream records without authorization.

## Safe automation boundary
The agent may automatically:
- Group candidate duplicates by source event reference and approved idempotency key.
- Compare delivery attempts and processing history.
- Flag likely duplicates and produce an evidence summary.
- Recommend the relevant idempotency/replay runbook.

The agent must not automatically delete events, suppress future account signals, reverse downstream actions, or mark an event as duplicate based only on matching account and approximate timestamp. Any deduplication action must use the approved business key and an authorized, auditable procedure.

## Validation and closure criteria
- The source event history confirms whether one or multiple legitimate events existed.
- Each logical source event has no more than one accepted business signal, according to the event contract.
- Retry and replay paths preserve idempotency.
- Any downstream correction is approved and auditable.
- Monitoring shows no continuing duplicate pattern.

## Historical occurrence examples
| Occurrence | Observation | Confirmed cause in this example | Outcome |
|---|---|---|---|
| 2026-06-09 | Same source event produced two signals | Retry path generated a new signal identity | Idempotency handling corrected and tested |
| 2026-10-27 | Duplicate processing occurred during load | Two workers processed the same event concurrently | Concurrency control corrected; duplicate candidates reviewed |

These are synthetic historical examples for testing retrieval, not claims about a real production environment.

## Retrieval hints
Match when an incident mentions: duplicate signal, repeated event, same account notification twice, replay, redelivery, idempotency, multiple consumers, or duplicate processing.
