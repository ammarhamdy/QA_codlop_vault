---
tc_id: TC-SR-083
title: Verify automatic technician assignment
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
| Mode | Automatic |
| T1 distance | 2 km |
| T2 | 4 km |

## Preconditions

- Both technicians active, available and matching.
- Company auto assignment enabled.

## Steps

1. Open the test order or relevant configuration and verify the baseline: mode = Automatic, t1 distance = 2 km, t2 = 4 km.
2. Pay company offer.
3. Wait for assignment.
4. Inspect selected technician.
5. Compare the resulting assigned provider and current job stage with the initial test data and the expected outcome below.

## Expected Result

- Nearest eligible available technician selected.
- Only one technician assigned.
