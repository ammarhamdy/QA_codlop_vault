---
tc_id: TC-SR-101
title: Verify additional payment failure
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — EC-024; BR-015
tags:
- test-case
- regression
- negative
---

## Test Data

| Field | Value |
|---|---|
| Extra | 100 SAR |
| Gateway | Declined |

## Preconditions

- Customer approved extra.
- Payment required.

## Steps

1. Open the test order or relevant configuration and verify the baseline: extra = 100 SAR, gateway = Declined.
2. Start extra payment.
3. Use declined sandbox method.
4. Inspect customer and provider financial details.
5. Compare the resulting original order total and additional-cost status with the initial test data and the expected outcome below.

## Expected Result

- Extra not recorded as paid.
- No successful extra payment entry created.
