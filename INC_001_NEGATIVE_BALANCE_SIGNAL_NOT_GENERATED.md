---
incident_id: INC-001
component: Distributor
category: signal_generation
severity: high
status: resolved_example
auto_resolution: conditional
systems_involved:
  - Account Balance Source
  - Distributor
  - Care Event Hub
tags:
  - negative-balance
  - missing-signal
  - event-eligibility
---

# INC-001 — Negative balance detected but signal not generated

## Summary
An account's available balance becomes negative, but the Distributor does not create the expected signal for Care Event Hub.

## Expected behaviour
When an eligible account balance changes from zero or positive to a negative value, the Distributor evaluates the event and creates the configured negative-balance signal. The signal is then made available for delivery to Care Event Hub.

> The exact eligibility rules (for example, whether the trigger is a balance transition or any negative balance) must be confirmed against the application's business rules. Do not infer them from this example.

## Symptoms and detection
- Monitoring shows an account balance below zero.
- No corresponding signal is recorded by the Distributor within the expected processing window.
- Care Event Hub has no event for the account and triggering balance update.
- Other accounts may continue to process normally.

## Example log pattern
```text
2026-11-18T10:14:22Z INFO  BalanceUpdate received accountRef=ACCT-78421
2026-11-18T10:14:22Z INFO  Eligibility evaluation started eventRef=EVT-90118
2026-11-18T10:14:22Z WARN  Signal not created eventRef=EVT-90118 reason=ELIGIBILITY_CHECK_FAILED
```

This is synthetic example data. Actual log wording, identifiers and timestamps will differ by environment.

## Possible root causes
1. The account or event is excluded by an eligibility rule.
2. The balance value is parsed incorrectly or has an unexpected sign/scale.
3. The event is rejected because a required account attribute is missing.
4. The Distributor's event-consumer or processing worker is unhealthy.
5. The balance update was not published to, or consumed by, the Distributor.
6. A configuration change altered the negative-balance threshold or event mapping.

## Diagnostic procedure
1. Capture the account reference, source event reference and balance-update timestamp.
2. Confirm the authoritative balance and currency with the source system.
3. Confirm the configured trigger rule and whether this event should qualify.
4. Search Distributor logs using the event reference; check whether the event was received.
5. Inspect the eligibility decision and its reason code.
6. Check required account attributes and payload validation results.
7. Check consumer/worker health, backlog and recent configuration deployments.
8. Determine whether a signal was created under a different correlation or idempotency key.

## Resolution guidance
- **If the event was never received:** investigate the upstream publication/consumption path. Restore the failed component using the approved operational runbook.
- **If the event was rejected by a valid business rule:** do not force signal creation. Record the exclusion reason and confirm the rule with the business owner if unexpected.
- **If required data is missing or malformed:** correct the source data through the approved process, then replay the original event only if replay is supported and authorized.
- **If a configuration regression is confirmed:** roll back or correct the configuration through change control, then process eligible events using the approved recovery procedure.

## Safe automation boundary
The agent may automatically:
- Gather correlated logs and health metrics.
- Check whether the source event was received and whether a signal already exists.
- Classify the failure using a known reason code.
- Recommend the relevant runbook.

The agent must not automatically override eligibility rules, invent missing account data, alter balances, or create/replay a financial event without an approved, idempotent recovery action and authorization.

## Validation and closure criteria
- The source event and eligibility decision are accounted for.
- Exactly one expected signal exists for an eligible event.
- Care Event Hub receipt/acknowledgment is confirmed, if available.
- No duplicate signal was introduced during recovery.
- The incident record contains the event reference, root cause, action and outcome.

## Historical occurrence examples
| Occurrence | Observation | Confirmed cause in this example | Outcome |
|---|---|---|---|
| 2026-08-12 | One eligible account had no signal | Required account attribute was absent | Source data corrected; authorized replay succeeded |
| 2026-10-03 | Several eligible events had no signals | Distributor worker stopped consuming events | Worker restored; backlog processed under runbook |

These are synthetic historical examples for testing retrieval, not claims about a real production environment.

## Retrieval hints
Match when an incident mentions: negative balance, no signal, missing event, signal not generated, eligibility check, event not consumed, or missing account attribute.
