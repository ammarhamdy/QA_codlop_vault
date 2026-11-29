---
tc_id: TC-SR-137
title: Verify rating window expiry
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-045
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Rating window | 7 days |
| Attempt | Day 8 |

## Preconditions

- Auto-completed order.
- No rating submitted.

## Steps

1. Open the test order or relevant configuration and verify the baseline: rating window = 7 days, attempt = Day 8.
2. Advance clock beyond window.
3. Open order rating action.
4. Attempt submission if available.
5. Compare the resulting order details and invoice or rating record with the initial test data and the expected outcome below.

## Expected Result

- Rating window closed.
- No late rating accepted.
