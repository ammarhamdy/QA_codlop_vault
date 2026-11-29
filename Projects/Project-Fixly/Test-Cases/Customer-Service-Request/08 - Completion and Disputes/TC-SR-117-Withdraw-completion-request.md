---
tc_id: TC-SR-117
title: Verify withdraw completion request
priority: High
status: Needs clarification
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §14
tags:
- test-case
- regression
- negative
- needs-clarification
---

## Test Data

| Field | Value |
|---|---|
| Order status | COMPLETION_REQUESTED |

## Preconditions

- Provider submitted completion.
- Customer has not responded.

## Steps

1. Open the test order or relevant configuration and verify the baseline: order status = COMPLETION_REQUESTED.
2. Open provider job.
3. Attempt to withdraw or edit completion request.
4. Inspect customer countdown.
5. Compare the resulting order status and completion or dispute record with the initial test data and the expected outcome below.

## Expected Result

- Pending: confirm reverse transition, timer reset and notification behavior.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
