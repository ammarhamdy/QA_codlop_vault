---
tc_id: TC-SR-074
title: Verify retry payment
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
| First attempt | Declined |
| Second | Success |

## Preconditions

- Request awaiting payment after confirmed failure.

## Steps

1. Open the test order or relevant configuration and verify the baseline: first attempt = Declined, second = Success.
2. Open checkout again.
3. Retry with successful sandbox method.
4. Wait for verification.
5. Inspect payment history.
6. Compare the resulting checkout, payment transaction and order status with the initial test data and the expected outcome below.

## Expected Result

- Successful retry confirms order once.
- Failed attempt not counted as paid.
