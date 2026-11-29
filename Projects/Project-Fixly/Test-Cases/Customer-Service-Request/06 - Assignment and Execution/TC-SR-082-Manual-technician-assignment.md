---
tc_id: TC-SR-082
title: Verify manual technician assignment
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-051
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Company | Company A |
| Technician | Active T1 |
| Mode | Manual |

## Preconditions

- Paid company job.
- Owner authorized.
- T1 approved and available.

## Steps

1. Open the test order or relevant configuration and verify the baseline: company = Company A, technician = Active T1, mode = Manual.
2. Open paid job as owner.
3. Select T1 and assign.
4. Inspect assignment and technician job list.
5. Compare the resulting assigned provider and current job stage with the initial test data and the expected outcome below.

## Expected Result

- Job assigned to one eligible technician.
- T1 receives assignment.
