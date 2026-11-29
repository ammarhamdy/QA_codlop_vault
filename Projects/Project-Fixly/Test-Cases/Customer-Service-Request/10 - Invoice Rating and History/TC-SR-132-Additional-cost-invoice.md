---
tc_id: TC-SR-132
title: Verify additional cost invoice
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §16
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Additional payment | 100 SAR |

## Preconditions

- Extra cost approved and paid.

## Steps

1. Open the test order or relevant configuration and verify the baseline: additional payment = 100 SAR.
2. Open financial history.
3. Select additional payment invoice.
4. Compare amount and order reference.
5. Compare the resulting order details and invoice or rating record with the initial test data and the expected outcome below.

## Expected Result

- Paid extra transaction shown with correct amount and linked order.
