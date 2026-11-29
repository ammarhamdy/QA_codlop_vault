---
tc_id: TC-SR-080
title: Verify financial ledger
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-017; BR-022
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Payment | Successful sandbox transaction |

## Preconditions

- Accepted offer.
- Ledger and audit access available.

## Steps

1. Open the test order or relevant configuration and verify the baseline: payment = Successful sandbox transaction.
2. Complete verified payment.
3. Open financial ledger.
4. Locate transaction by reference.
5. Inspect audit history.
6. Compare the resulting checkout, payment transaction and order status with the initial test data and the expected outcome below.

## Expected Result

- Immutable financial entry exists.
- Payment and order status changes audited.
