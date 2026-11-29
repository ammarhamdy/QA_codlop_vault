---
tc_id: TC-SR-126
title: Verify provider no-show
priority: High
status: Needs clarification
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — EC-020; SCH-08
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
| Late threshold | 30 minutes |

## Preconditions

- Scheduled paid job.
- Provider does not arrive.

## Steps

1. Open the test order or relevant configuration and verify the baseline: appointment = 4 PM, late threshold = 30 minutes.
2. Advance clock beyond 4:30 PM.
3. Inspect customer and admin views.
4. Record no-show classification and financial options.
5. Compare the resulting order status, payment and refund records with the initial test data and the expected outcome below.

## Expected Result

- No-show classification follows configured SCH-08.
- Refund and compensation policy pending.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
