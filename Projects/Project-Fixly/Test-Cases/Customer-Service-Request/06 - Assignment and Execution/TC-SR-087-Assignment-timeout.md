---
tc_id: TC-SR-087
title: Verify assignment timeout
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-052
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Assignment timeout | 10 minutes |

## Preconditions

- Paid company job assigned.
- Technician does not respond.

## Steps

1. Open the test order or relevant configuration and verify the baseline: assignment timeout = 10 minutes.
2. Wait configured timeout.
3. Inspect owner notifications.
4. Open assignment board.
5. Compare the resulting assigned provider and current job stage with the initial test data and the expected outcome below.

## Expected Result

- Expired assignment returns to owner.
- Owner alerted for reassignment.
