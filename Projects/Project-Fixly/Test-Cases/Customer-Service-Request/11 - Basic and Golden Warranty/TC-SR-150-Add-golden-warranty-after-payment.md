---
tc_id: TC-SR-150
title: Verify add golden warranty after payment
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-031
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Order | Paid |
| Golden | None |

## Preconditions

- Order paid without golden warranty.

## Steps

1. Open the test order or relevant configuration and verify the baseline: order = Paid, golden = None.
2. Open order details.
3. Attempt to add golden warranty after payment.
4. Compare the resulting warranty or guarantee record and relevant financial entries with the initial test data and the expected outcome below.

## Expected Result

- Post-payment purchase not permitted under pre-payment selection rule.
