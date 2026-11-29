---
tc_id: TC-SR-128
title: Verify cancellation audit
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §19
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Actor | Customer |
| Reason | No longer needed |
| Stage | PENDING |

## Preconditions

- Cancellation permitted.
- Audit access available.

## Steps

1. Open the test order or relevant configuration and verify the baseline: actor = Customer, reason = No longer needed, stage = PENDING.
2. Cancel request with reason if prompted.
3. Open admin order history.
4. Inspect cancellation record.
5. Compare the resulting order status, payment and refund records with the initial test data and the expected outcome below.

## Expected Result

- Actor, reason, timestamp and applicable financial effects recorded.
