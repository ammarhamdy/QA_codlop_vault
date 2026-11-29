---
tc_id: TC-SR-037
title: Verify maximum scheduling horizon
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — AC-Setting-17
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Maximum advance | 30 days |

## Preconditions

- Admin configured horizon.
- Scheduling enabled.

## Steps

1. Open date selector.
2. Navigate to day 30.
3. Attempt to select day 31.
4. Check both the final permitted date and the next date.

## Expected Result

- Date selection does not extend beyond configured 30-day horizon.
- The configured 30-day boundary is enforced; day 31 cannot be selected.
