---
tc_id: TC-SR-143
title: Verify basic guarantee timer start
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-061
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Basic hold | 24 hours |
| Completion request | 10 AM |

## Preconditions

- Paid job IN_PROGRESS.
- Basic guarantee held.

## Steps

1. Open the test order or relevant configuration and verify the baseline: basic hold = 24 hours, completion request = 10 AM.
2. Record hold state before completion request.
3. Submit completion at 10 AM.
4. Inspect guarantee deadline.
5. Compare the resulting warranty or guarantee record and relevant financial entries with the initial test data and the expected outcome below.

## Expected Result

- Hold countdown starts at completion request.
- Deadline 10 AM next day.
