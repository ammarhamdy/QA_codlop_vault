---
tc_id: TC-SR-105
title: Verify pending confirmation card
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §14
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Order status | COMPLETION_REQUESTED |

## Preconditions

- Provider submitted completion.
- Customer has not responded.

## Steps

1. Open the test order or relevant configuration and verify the baseline: order status = COMPLETION_REQUESTED.
2. Open customer Home.
3. Inspect pending confirmation card.
4. Open My Requests and same order.
5. Compare the resulting order status and completion or dispute record with the initial test data and the expected outcome below.

## Expected Result

- Pending confirmation card available.
- Confirm and Report a problem actions displayed.
