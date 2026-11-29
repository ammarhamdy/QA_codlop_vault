---
tc_id: TC-SR-086
title: Verify reject assignment
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-052
tags:
- test-case
- regression
- negative
---

## Test Data

| Field | Value |
|---|---|
| Technician | T1 |
| Decision | Decline |

## Preconditions

- Paid company job assigned to T1.
- Owner notifications enabled.

## Steps

1. Open the test order or relevant configuration and verify the baseline: technician = T1, decision = Decline.
2. Open assignment as T1.
3. Decline.
4. Open owner job list and notifications.
5. Compare the resulting assigned provider and current job stage with the initial test data and the expected outcome below.

## Expected Result

- Job returns to owner for reassignment.
- Owner alerted.
