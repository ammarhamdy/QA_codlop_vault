---
tc_id: TC-SR-075
title: Verify captured payment without confirmation
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — EC-017; §11
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Gateway | Captured |
| Order confirmation | Interrupted |

## Preconditions

- Sandbox supports interrupted processing.

## Steps

1. Open the test order or relevant configuration and verify the baseline: gateway = Captured, order confirmation = Interrupted.
2. Pay successfully at gateway.
3. Simulate failure before order confirmation.
4. Restore service and run reconciliation.
5. Inspect transaction and order.
6. Compare the resulting checkout, payment transaction and order status with the initial test data and the expected outcome below.

## Expected Result

- Captured payment reconciled to safe confirmation or refund.
- No duplicate charge.
