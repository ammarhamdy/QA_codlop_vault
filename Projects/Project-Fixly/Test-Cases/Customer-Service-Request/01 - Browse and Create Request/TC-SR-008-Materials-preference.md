---
tc_id: TC-SR-008
title: Verify materials preference
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §8
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Materials | Yes |
| Note | Bring replacement capacitor |

## Preconditions

- Customer is registered and logged in.
- AC Repair form open.

## Steps

1. Open the materials section of the AC Repair request.
2. Select Yes and enter Bring replacement capacitor.
3. Complete the remaining valid request fields and review the materials information.
4. Submit and reopen the request details.

## Expected Result

- The materials preference is saved as Yes.
- The materials note matches the entered text.
- The information remains associated with the correct service request.
