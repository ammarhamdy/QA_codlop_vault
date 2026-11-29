---
tc_id: TC-SR-108
title: Verify midpoint reminder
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
| Reminder | 24 hours |

## Preconditions

- Completion requested.
- No response or dispute.
- Notifications enabled.

## Steps

1. Open the test order or relevant configuration and verify the baseline: window = 48 hours, reminder = 24 hours.
2. Configure reminder timing.
3. Advance clock to midpoint.
4. Check customer notifications.
5. Compare the resulting order status and completion or dispute record with the initial test data and the expected outcome below.

## Expected Result

- Midpoint reminder delivered at configured time.
- Order still awaiting confirmation.
