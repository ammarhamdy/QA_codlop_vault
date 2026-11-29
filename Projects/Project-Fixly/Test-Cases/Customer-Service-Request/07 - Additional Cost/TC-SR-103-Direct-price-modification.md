---
tc_id: TC-SR-103
title: Verify direct price modification
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-016
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Settled total | 200 SAR |
| Attempted total | 300 SAR |

## Preconditions

- Paid order.
- No approved additional cost.

## Steps

1. Open the test order or relevant configuration and verify the baseline: settled total = 200 SAR, attempted total = 300 SAR.
2. Attempt direct price modification through provider interface or test API.
3. Refresh customer and financial records.
4. Compare the resulting original order total and additional-cost status with the initial test data and the expected outcome below.

## Expected Result

- Direct modification rejected.
- Settled total unchanged.
