---
tc_id: TC-SR-043
title: Verify approved reschedule
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — SCH-06
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Original | Thursday 4–6 PM |
| New | Friday 4–6 PM |

## Preconditions

- Confirmed appointment.
- New slot valid and free.

## Steps

1. Request new time as customer.
2. Open request as provider.
3. Approve change.
4. Refresh both accounts.
5. Inspect the appointment before and after the other party accepts.

## Expected Result

- New appointment is adopted only after approval.
- Both accounts show new time.
- The original appointment remains until approval; after approval the new Friday slot is saved.
