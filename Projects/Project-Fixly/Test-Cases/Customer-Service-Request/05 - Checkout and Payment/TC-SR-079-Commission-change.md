---
tc_id: TC-SR-079
title: Verify commission change
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-021; AC-Setting-15
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Original commission | 10% |
| New commission | 15% |
| Service | 200 SAR |

## Preconditions

- Order paid under original commission.
- Admin can change commission.

## Steps

1. Open the test order or relevant configuration and verify the baseline: original commission = 10%, new commission = 15%, service = 200 SAR.
2. Record original order commission.
3. Change setting to 15%.
4. Inspect old order.
5. Create and pay new eligible order.
6. Compare the resulting checkout, payment transaction and order status with the initial test data and the expected outcome below.

## Expected Result

- Old order retains snapshot.
- New order uses new applicable rule.
