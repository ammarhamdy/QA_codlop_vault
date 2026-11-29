---
tc_id: TC-SR-085
title: Verify accept assignment
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-053
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Technician | T1 |
| Photo | Configured profile |
| Vehicle | Test vehicle |

## Preconditions

- T1 has pending assignment.
- Customer owns paid job.

## Steps

1. Open the test order or relevant configuration and verify the baseline: technician = T1, photo = Configured profile, vehicle = Test vehicle.
2. Open assignment as T1.
3. Accept within timeout.
4. Refresh customer tracking.
5. Compare the resulting assigned provider and current job stage with the initial test data and the expected outcome below.

## Expected Result

- Assignment accepted.
- Customer sees correct technician name, photo and vehicle.
