---
tc_id: TC-SR-106
title: Verify separate timers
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
| Work duration | 90 minutes |
| Confirmation window | 48 hours |

## Preconditions

- Completion request submitted after 90 minutes of work.

## Steps

1. Open the test order or relevant configuration and verify the baseline: work duration = 90 minutes, confirmation window = 48 hours.
2. Open customer details.
3. Inspect work duration and confirmation countdown.
4. Refresh after elapsed time.
5. Compare the resulting order status and completion or dispute record with the initial test data and the expected outcome below.

## Expected Result

- Work duration remains separate from remaining confirmation time.
- Countdown decreases independently.
