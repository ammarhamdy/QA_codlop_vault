---
tc_id: TC-SR-109
title: Verify final reminder
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-042
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Window | 48 hours |
| Reminder | 2 hours before end |

## Preconditions

- Completion requested.
- No response or dispute.

## Steps

1. Open the test order or relevant configuration and verify the baseline: window = 48 hours, reminder = 2 hours before end.
2. Advance clock to hour 46.
3. Inspect notifications and order state.
4. Compare the resulting order status and completion or dispute record with the initial test data and the expected outcome below.

## Expected Result

- Final reminder delivered two hours before deadline.
- Order not prematurely completed.
