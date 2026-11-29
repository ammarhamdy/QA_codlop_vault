---
tc_id: TC-SR-042
title: Verify appointment reminders
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — AC-Setting-18; §8A
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Reminders | 24 hours and 1 hour before appointment |

## Preconditions

- Confirmed scheduled request.
- Notifications enabled.

## Steps

1. Configure reminder timings.
2. Advance test clock to 24 hours before.
3. Check both accounts.
4. Repeat at one hour.
5. Record the notification timestamps on both accounts.

## Expected Result

- Both customer and provider receive reminders at configured times.
- Both parties receive reminders at the configured 24-hour and one-hour offsets.
