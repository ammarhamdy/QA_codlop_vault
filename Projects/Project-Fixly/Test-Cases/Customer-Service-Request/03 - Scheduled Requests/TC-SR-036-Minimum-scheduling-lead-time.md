---
tc_id: TC-SR-036
title: Verify minimum scheduling lead time
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — AC-Setting-16
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Current time | 10 AM |
| Minimum lead | 2 hours |

## Preconditions

- Admin configured minimum lead time.

## Steps

1. Open schedule for today.
2. Inspect slots before noon.
3. Select a valid slot at or after noon.
4. Check the boundary at exactly noon as well as the preceding available slot.

## Expected Result

- Times before noon unavailable.
- Valid later slots selectable subject to working hours.
- At 10 AM with a two-hour minimum, no slot earlier than noon is selectable.
