---
tc_id: TC-SR-139
title: Verify request history
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — CUS-070/071; §14
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Order status | COMPLETED |
| Service | AC Repair |

## Preconditions

- Customer owns completed order.

## Steps

1. Open the test order or relevant configuration and verify the baseline: order status = COMPLETED, service = AC Repair.
2. Open My Requests.
3. Locate completed request.
4. Open details.
5. Compare status and service.
6. Compare the resulting order details and invoice or rating record with the initial test data and the expected outcome below.

## Expected Result

- Completed request remains accessible.
- Correct historical details displayed.
