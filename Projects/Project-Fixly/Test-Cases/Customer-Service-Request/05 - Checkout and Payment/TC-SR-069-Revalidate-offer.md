---
tc_id: TC-SR-069
title: Verify revalidate offer
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-010
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Offer | 200 SAR |
| Validity | Invalid before payment |

## Preconditions

- Customer opened checkout with valid offer initially.

## Steps

1. Open the test order or relevant configuration and verify the baseline: offer = 200 SAR, validity = Invalid before payment.
2. Invalidate offer in test environment.
3. Attempt to start payment.
4. Inspect checkout and order state.
5. Compare the resulting checkout, payment transaction and order status with the initial test data and the expected outcome below.

## Expected Result

- Offer revalidated before payment.
- Invalid offer cannot confirm job.
