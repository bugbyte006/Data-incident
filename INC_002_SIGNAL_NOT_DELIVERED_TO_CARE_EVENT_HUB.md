---
incident_id: INC-002
component: Distributor
category: event_delivery
severity: high
status: resolved_example
auto_resolution: conditional
systems_involved:
  - Distributor
  - Care Event Hub
tags:
  - delivery-failure
  - timeout
  - retry
  - event-hub
---

# INC-002 — Signal generated but not delivered to Care Event Hub

## Summary
The Distributor successfully creates a negative-balance signal, but Care Event Hub does not receive or acknowledge it within the expected delivery window.

## Expected behaviour
A valid signal created by the Distributor is delivered to Care Event Hub. The delivery outcome is recorded so that failures can be retried or escalated without losing or duplicating the event.

## Symptoms and detection
- Distributor logs show signal creation.
- Delivery status remains pending, failed or unacknowledged.
- Care Event Hub has no matching event, or its receipt cannot be confirmed.
- Delivery retries or queue/backlog depth increase.

## Example log pattern
```text
2026-11-19T08:31:02Z INFO  SignalCreated signalRef=SIG-55291 eventRef=EVT-11207
2026-11-19T08:31:03Z ERROR DeliveryAttemptFailed signalRef=SIG-55291 reason=DESTINATION_TIMEOUT
2026-11-19T08:31:13Z WARN  RetryScheduled signalRef=SIG-55291 attempt=2
```

This is synthetic example data. `DESTINATION_TIMEOUT` is an illustrative reason code, not a guaranteed system code.

## Possible root causes
1. Care Event Hub is unavailable or degraded.
2. Network connectivity, DNS, TLS or endpoint configuration is incorrect.
3. Authentication credentials or authorization have expired or changed.
4. The destination rejects the payload because of schema or validation errors.
5. A delivery worker is stopped or the outbound queue is blocked.
6. A timeout occurs after Care Event Hub has accepted the event but before the Distributor receives the acknowledgment.

## Diagnostic procedure
1. Record signal reference, source event reference, creation time and current delivery status.
2. Check Care Event Hub service health and its published incident/status information.
3. Review Distributor delivery logs and distinguish connection errors, timeouts, authorization failures and payload rejections.
4. Check outbound queue depth, oldest-message age, retry count and worker health.
5. Verify endpoint, certificate and credential status through approved secret/configuration tooling. Never print secrets into logs or incident notes.
6. Search Care Event Hub using the signal reference or correlation identifier to determine whether it already accepted the event.
7. Check for recent deployment, network, certificate, credential or schema changes.

## Resolution guidance
- **Destination unavailable:** follow the service recovery runbook; allow controlled retries after health is restored.
- **Authentication/authorization failure:** route to the authorized service owner to restore the approved credential or permission. Do not expose or copy secrets.
- **Payload/schema rejection:** compare the payload with the currently approved contract and correct the producer mapping through change control.
- **Queue/worker issue:** restore the worker or queue using the operational runbook, then drain the backlog at a controlled rate.
- **Ambiguous timeout:** first check whether the destination accepted the event. Retry only with the supported idempotency mechanism; otherwise escalate to prevent duplicate downstream processing.

## Safe automation boundary
The agent may automatically:
- Check destination health, queue depth and retry metrics.
- Categorize errors and identify recent related changes.
- Verify whether the signal is already present at the destination.
- Trigger a pre-approved health check or bounded retry when the event is confirmed not to have been accepted and idempotency is guaranteed.

The agent must not blindly resend an event after an ambiguous timeout, change credentials, bypass authorization, or modify the event payload in production without approval.

## Validation and closure criteria
- Care Event Hub receipt or acknowledgment is confirmed.
- Distributor delivery status is updated consistently.
- The event is present exactly once according to the agreed idempotency key.
- Queue depth and retry rate return to normal.
- No related events remain stuck beyond the service objective.

## Historical occurrence examples
| Occurrence | Observation | Confirmed cause in this example | Outcome |
|---|---|---|---|
| 2026-07-22 | Delivery attempts timed out | Care Event Hub had a temporary service interruption | Delivery recovered after service restoration |
| 2026-09-14 | Events were rejected | Producer payload used an outdated schema version | Mapping updated through change control; affected events replayed safely |

These are synthetic historical examples for testing retrieval, not claims about a real production environment.

## Retrieval hints
Match when an incident mentions: signal created but not received, Care Event Hub unavailable, delivery failure, timeout, retry queue, acknowledgment missing, authentication failure, or payload rejected.
