---
tc_id: TC-SR-077
title: Verify concurrent payment
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §17; EC-035
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Devices | 2 |
| Request | Same unpaid order |

## Preconditions

- Customer logged in on both devices.
- Sandbox ready.

## Steps

1. Open the test order or relevant configuration and verify the baseline: devices = 2, request = Same unpaid order.
2. Open checkout on both devices.
3. Submit payment concurrently.
4. Inspect gateway transactions and order.
5. Compare the resulting checkout, payment transaction and order status with the initial test data and the expected outcome below.

## Expected Result

- No duplicate capture or confirmation.
- Only one successful payment for order.
