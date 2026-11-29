---
tc_id: TC-SR-044
title: Verify rejected reschedule
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — SCH-06
tags:
- test-case
- regression
- negative
---

## Test Data

| Field | Value |
|---|---|
| Original | Thursday 4–6 PM |
| Proposed | Friday 4–6 PM |

## Preconditions

- Confirmed appointment.
- New slot valid.

## Steps

1. Request new time.
2. Reject as other party.
3. Refresh appointment details.
4. Reopen the appointment after rejection.

## Expected Result

- New time is not adopted.
- Policy if original appointment cannot be attended remains open.
- The original Thursday appointment remains; the refused Friday slot is not confirmed.
