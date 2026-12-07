---
tc_id: TC-SR-078
title: Verify disabled payment method
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — AC-Setting-12
tags:
- test-case
- regression
- negative
---

## Test Data

| Field | Value |
|---|---|
| Method | STC Pay |
| Setting | Disabled |

## Preconditions

- STC Pay initially enabled.
- Admin can manage methods.

## Steps

1. Open the test order or relevant configuration and verify the baseline: method = STC Pay, setting = Disabled.
2. Disable STC Pay and save.
3. Open customer checkout.
4. Inspect available methods.
5. Compare the resulting checkout, payment transaction and order status with the initial test data and the expected outcome below.

## Expected Result

- Disabled method not available.
- Other enabled methods remain selectable.
