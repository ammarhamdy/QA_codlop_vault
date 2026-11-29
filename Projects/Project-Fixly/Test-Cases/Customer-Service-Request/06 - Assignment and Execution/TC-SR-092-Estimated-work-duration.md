---
tc_id: TC-SR-092
title: Verify estimated work duration
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-058
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Estimate | 2 hours |
| Actual elapsed | 30 minutes |

## Preconditions

- Accepted offer contains estimate.
- Job in progress.

## Steps

1. Open the test order or relevant configuration and verify the baseline: estimate = 2 hours, actual elapsed = 30 minutes.
2. Open customer tracking after 30 minutes of work.
3. Compare estimate and elapsed time.
4. Compare the resulting assigned provider and current job stage with the initial test data and the expected outcome below.

## Expected Result

- Estimate shown separately and labelled estimate.
- Actual elapsed time remains accurate.
