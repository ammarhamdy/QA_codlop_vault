---
tc_id: TC-SR-136
title: Verify rate auto-completed service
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
| Completion | SYSTEM |
| Rating window | 7 days |
| Attempt | Day 2 |

## Preconditions

- Order auto-completed.
- No prior rating.

## Steps

1. Open the test order or relevant configuration and verify the baseline: completion = SYSTEM, rating window = 7 days, attempt = Day 2.
2. Open order within window.
3. Submit provider rating.
4. Check saved result.
5. Compare the resulting order details and invoice or rating record with the initial test data and the expected outcome below.

## Expected Result

- Rating available within configured window.
- Rating linked to auto-completed order.
