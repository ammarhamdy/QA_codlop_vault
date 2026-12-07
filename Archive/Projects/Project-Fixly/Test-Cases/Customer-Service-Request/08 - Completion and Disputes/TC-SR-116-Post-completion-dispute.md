---
tc_id: TC-SR-116
title: Verify post-completion dispute
priority: High
status: Needs clarification
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §20
tags:
- test-case
- regression
- positive
- needs-clarification
---

## Test Data

| Field | Value |
|---|---|
| Order status | COMPLETED |
| Elapsed | 2 days |

## Preconditions

- Customer owns completed order.

## Steps

1. Open the test order or relevant configuration and verify the baseline: order status = COMPLETED, elapsed = 2 days.
2. Open completed details.
3. Look for dispute action.
4. Attempt submission if available.
5. Compare the resulting order status and completion or dispute record with the initial test data and the expected outcome below.

## Expected Result

- Pending: confirm post-completion dispute eligibility and time window.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
