---
tc_id: TC-SR-100
title: Verify reject essential additional cost
priority: High
status: Needs clarification
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — EC-023; §13
tags:
- test-case
- regression
- negative
- needs-clarification
---

## Test Data

| Field | Value |
|---|---|
| Original | 200 SAR |
| Essential extra | 150 SAR |

## Preconditions

- Job IN_PROGRESS.
- Original work cannot be completed without part.

## Steps

1. Open the test order or relevant configuration and verify the baseline: original = 200 SAR, essential extra = 150 SAR.
2. Submit essential extra.
3. Reject as customer.
4. Inspect escalation or cancellation options.
5. Check payment state.
6. Compare the resulting original order total and additional-cost status with the initial test data and the expected outcome below.

## Expected Result

- Original price not increased without approval.
- Escalation/cancellation follows approved policy.
- Financial outcome requires clarification.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
