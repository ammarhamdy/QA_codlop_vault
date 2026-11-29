---
tc_id: TC-SR-111
title: Verify open dispute
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §14; §20
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Reason | Work not resolved |
| Description | AC still warm |
| Evidence | photo.jpg |

## Preconditions

- Order COMPLETION_REQUESTED.
- Dispute action available.

## Steps

1. Open the test order or relevant configuration and verify the baseline: reason = Work not resolved, description = AC still warm, evidence = photo.jpg.
2. Select Report a problem.
3. Enter available reason, description and evidence.
4. Submit.
5. Inspect request and countdown.
6. Compare the resulting order status and completion or dispute record with the initial test data and the expected outcome below.

## Expected Result

- Status DISPUTED.
- Evidence associated with order.
- Auto completion countdown stops.
