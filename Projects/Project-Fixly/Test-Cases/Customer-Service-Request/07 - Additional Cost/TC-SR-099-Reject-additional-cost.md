---
tc_id: TC-SR-099
title: Verify reject additional cost
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §13
tags:
- test-case
- regression
- negative
---

## Test Data

| Field | Value |
|---|---|
| Original | 200 SAR |
| Extra | 100 SAR |
| Decision | Reject |

## Preconditions

- Original scope can still be completed.
- Extra pending.

## Steps

1. Open the test order or relevant configuration and verify the baseline: original = 200 SAR, extra = 100 SAR, decision = Reject.
2. Reject extra as customer.
3. Open provider job.
4. Continue original scope.
5. Inspect financial details.
6. Compare the resulting original order total and additional-cost status with the initial test data and the expected outcome below.

## Expected Result

- Original agreement remains unchanged.
- Rejected extra not charged.
