---
tc_id: TC-SR-127
title: Verify customer no-show
priority: High
status: Needs clarification
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — EC-021
tags:
- test-case
- regression
- negative
- needs-clarification
---

## Test Data

| Field | Value |
|---|---|
| Appointment | 4 PM |
| Customer | Unavailable |

## Preconditions

- Scheduled job.
- Provider attends.

## Steps

1. Open the test order or relevant configuration and verify the baseline: appointment = 4 PM, customer = Unavailable.
2. Mark provider arrival.
3. Record customer absence using available action.
4. Inspect order and financial options.
5. Compare the resulting order status, payment and refund records with the initial test data and the expected outcome below.

## Expected Result

- Pending: confirm customer no-show process and financial consequences.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
