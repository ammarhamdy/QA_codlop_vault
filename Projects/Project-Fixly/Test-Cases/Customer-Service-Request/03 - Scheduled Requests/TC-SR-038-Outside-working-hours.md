---
tc_id: TC-SR-038
title: Verify outside working hours
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — SCH-03; EC-041
tags:
- test-case
- regression
- negative
---

## Test Data

| Field | Value |
|---|---|
| Working hours | 8 AM–10 PM |
| Requested time | 11 PM |

## Preconditions

- Category schedule configured.

## Steps

1. Open scheduling.
2. Select category and date.
3. Attempt selection outside working hours.
4. Try a valid in-hours slot as a control.

## Expected Result

- Out-of-hours appointment cannot be selected or submitted.
- 11 PM is outside the configured 8 AM–10 PM hours and is not accepted.
