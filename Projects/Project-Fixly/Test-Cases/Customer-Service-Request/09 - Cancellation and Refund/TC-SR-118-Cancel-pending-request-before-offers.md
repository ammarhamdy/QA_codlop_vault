---
tc_id: TC-SR-118
title: Verify cancel pending request before offers
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §8
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Order status | PENDING |
| Offers | 0 |

## Preconditions

- Customer owns unpaid request.

## Steps

1. Open the test order or relevant configuration and verify the baseline: order status = PENDING, offers = 0.
2. Open request.
3. Choose cancellation.
4. Confirm.
5. Inspect history and charges.
6. Compare the resulting order status, payment and refund records with the initial test data and the expected outcome below.

## Expected Result

- Status CANCELLED.
- No cancellation fee.
