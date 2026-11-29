---
tc_id: TC-SR-119
title: Verify cancel after offer selection
priority: High
status: Needs clarification
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §19
tags:
- test-case
- regression
- positive
- needs-clarification
---

## Test Data

| Field | Value |
|---|---|
| Order status | AWAITING_PAYMENT |
| Paid | 0 SAR |

## Preconditions

- Customer accepted offer.
- Payment not started.

## Steps

1. Open the test order or relevant configuration and verify the baseline: order status = AWAITING_PAYMENT, paid = 0 SAR.
2. Open checkout or request details.
3. Attempt cancellation.
4. Inspect selected offer and request state.
5. Compare the resulting order status, payment and refund records with the initial test data and the expected outcome below.

## Expected Result

- Pending: confirm cancellation permission and offer handling before payment.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
