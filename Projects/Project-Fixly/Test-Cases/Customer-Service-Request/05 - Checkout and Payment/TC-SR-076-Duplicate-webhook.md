---
tc_id: TC-SR-076
title: Verify duplicate webhook
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — EC-033; §17
tags:
- test-case
- regression
- negative
---

## Test Data

| Field | Value |
|---|---|
| Transaction reference | PAY-TEST-76 |
| Callbacks | 2 identical success events |

## Preconditions

- Valid sandbox transaction.
- Webhook test access.

## Steps

1. Open the test order or relevant configuration and verify the baseline: transaction reference = PAY-TEST-76, callbacks = 2 identical success events.
2. Deliver signed success callback.
3. Record ledger and order status.
4. Replay same callback.
5. Compare records.
6. Compare the resulting checkout, payment transaction and order status with the initial test data and the expected outcome below.

## Expected Result

- Only one payment entry and order confirmation.
- Duplicate callback has no duplicate financial effect.
