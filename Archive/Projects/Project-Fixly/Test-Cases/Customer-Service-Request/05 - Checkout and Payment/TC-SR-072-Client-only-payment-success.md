---
tc_id: TC-SR-072
title: Verify client-only payment success
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-011
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Gateway UI | Success |
| Server verification | Missing |

## Preconditions

- Accepted offer.
- Test gateway can suppress verification.

## Steps

1. Open the test order or relevant configuration and verify the baseline: gateway ui = Success, server verification = Missing.
2. Start payment.
3. Simulate client success without server verification.
4. Refresh request and provider view.
5. Compare the resulting checkout, payment transaction and order status with the initial test data and the expected outcome below.

## Expected Result

- Job remains unconfirmed.
- Client success alone does not authorize execution.
