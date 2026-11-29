---
tc_id: TC-SR-068
title: Verify checkout summary
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §11
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Service price | 200 SAR |
| Tax and fees | Configured values |

## Preconditions

- Valid accepted offer.
- Checkout available.

## Steps

1. Open the test order or relevant configuration and verify the baseline: service price = 200 SAR, tax and fees = Configured values.
2. Open checkout.
3. Compare service price with accepted offer.
4. Inspect tax and fee lines.
5. Recalculate displayed total.
6. Compare the resulting checkout, payment transaction and order status with the initial test data and the expected outcome below.

## Expected Result

- Applicable charges are itemized.
- Total equals sum of displayed charges.
