---
tc_id: TC-SR-070
title: Verify offer expires during payment
priority: High
status: Needs clarification
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §11
tags:
- test-case
- regression
- positive
- needs-clarification
---

## Test Data

| Field | Value |
|---|---|
| Offer expiry | 12:00 |
| Payment start | 11:59 |
| Callback | 12:01 |

## Preconditions

- Accepted offer.
- Sandbox supports delayed callback.

## Steps

1. Open the test order or relevant configuration and verify the baseline: offer expiry = 12:00, payment start = 11:59, callback = 12:01.
2. Start payment before expiry.
3. Delay successful callback until after expiry.
4. Inspect order and transaction.
5. Compare the resulting checkout, payment transaction and order status with the initial test data and the expected outcome below.

## Expected Result

- Pending: confirm lock duration and handling of captured payment after expiry.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
