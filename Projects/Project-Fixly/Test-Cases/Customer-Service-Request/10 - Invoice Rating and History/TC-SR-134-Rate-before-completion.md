---
tc_id: TC-SR-134
title: Verify rate before completion
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-024
tags:
- test-case
- regression
- negative
---

## Test Data

| Field | Value |
|---|---|
| Order status | IN_PROGRESS |

## Preconditions

- Customer owns active job.

## Steps

1. Open the test order or relevant configuration and verify the baseline: order status = IN_PROGRESS.
2. Open job details.
3. Look for provider rating action.
4. Attempt rating through test API if available.
5. Compare the resulting order details and invoice or rating record with the initial test data and the expected outcome below.

## Expected Result

- Provider rating not allowed before completion.
- No rating record created.
