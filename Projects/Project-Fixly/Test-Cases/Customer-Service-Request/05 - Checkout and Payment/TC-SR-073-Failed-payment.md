---
tc_id: TC-SR-073
title: Verify failed payment
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — EC-016; §11
tags:
- test-case
- regression
- negative
---

## Test Data

| Field | Value |
|---|---|
| Gateway result | Declined |

## Preconditions

- Accepted offer.
- Checkout ready.

## Steps

1. Open the test order or relevant configuration and verify the baseline: gateway result = Declined.
2. Choose declined sandbox payment.
3. Submit.
4. Inspect failure screen and request state.
5. Compare the resulting checkout, payment transaction and order status with the initial test data and the expected outcome below.

## Expected Result

- Payment failure communicated.
- Job not confirmed.
- Retry available.
