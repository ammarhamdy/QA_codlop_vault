---
tc_id: TC-SR-098
title: Verify approve additional cost
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-014–015
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Extra | 100 SAR |
| Decision | Approve |

## Preconditions

- Additional cost pending.
- Sandbox ready if payment required.

## Steps

1. Open the test order or relevant configuration and verify the baseline: extra = 100 SAR, decision = Approve.
2. Open extra cost as customer.
3. Approve explicitly.
4. Complete required payment.
5. Inspect order financial details.
6. Compare the resulting original order total and additional-cost status with the initial test data and the expected outcome below.

## Expected Result

- Approval recorded.
- Paid extra included in order total once.
