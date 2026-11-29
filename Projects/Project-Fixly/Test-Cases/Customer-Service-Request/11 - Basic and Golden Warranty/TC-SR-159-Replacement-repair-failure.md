---
tc_id: TC-SR-159
title: Verify replacement repair failure
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — EC-045
tags:
- test-case
- regression
- negative
---

## Test Data

| Field | Value |
|---|---|
| Replacement repair | Unsuccessful |

## Preconditions

- Approved claim assigned to replacement.

## Steps

1. Open the test order or relevant configuration and verify the baseline: replacement repair = Unsuccessful.
2. Record unsuccessful repair.
3. Open admin claim decision.
4. Select approved refund resolution.
5. Inspect financial records.
6. Compare the resulting warranty or guarantee record and relevant financial entries with the initial test data and the expected outcome below.

## Expected Result

- Partial or full refund follows admin decision.
- Outcome and financial movement recorded.
