---
tc_id: TC-SR-097
title: Verify request additional cost
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §13
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Original service | 200 SAR |
| Extra | 100 SAR |
| Reason | Replacement part |

## Preconditions

- Paid job IN_PROGRESS.
- Provider authorized.

## Steps

1. Open the test order or relevant configuration and verify the baseline: original service = 200 SAR, extra = 100 SAR, reason = Replacement part.
2. Open additional cost form.
3. Enter reason, description and amount.
4. Submit.
5. Open customer request.
6. Compare the resulting original order total and additional-cost status with the initial test data and the expected outcome below.

## Expected Result

- Customer sees additional cost with correct reason and amount.
- Original total not silently changed.
