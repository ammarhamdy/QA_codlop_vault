---
tc_id: TC-SR-084
title: Verify unapproved technician assignment
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-049
tags:
- test-case
- regression
- negative
---

## Test Data

| Field | Value |
|---|---|
| Technician | Unapproved ID |

## Preconditions

- Paid company job.
- Owner can assign.
- Technician not verified.

## Steps

1. Open the test order or relevant configuration and verify the baseline: technician = Unapproved ID.
2. Open assignment screen.
3. Attempt to select unapproved technician.
4. Submit assignment if possible.
5. Compare the resulting assigned provider and current job stage with the initial test data and the expected outcome below.

## Expected Result

- Unapproved technician cannot receive assignment.
- Job remains available for eligible assignment.
