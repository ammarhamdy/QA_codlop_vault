---
tc_id: TC-SR-071
title: Verify successful payment
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-011; §11
tags:
- test-case
- regression
- positive
- smoke
---

## Test Data

| Field | Value |
|---|---|
| Offer | 200 SAR |
| Gateway | Sandbox success |

## Preconditions

- Accepted offer.
- Checkout ready.

## Steps

1. Open the test order or relevant configuration and verify the baseline: offer = 200 SAR, gateway = Sandbox success.
2. Submit payment using successful sandbox method.
3. Wait for verified server result.
4. Open request and provider view.
5. Compare the resulting checkout, payment transaction and order status with the initial test data and the expected outcome below.

## Expected Result

- Payment recorded once.
- Order confirmed only after verification.
- Both parties notified.
