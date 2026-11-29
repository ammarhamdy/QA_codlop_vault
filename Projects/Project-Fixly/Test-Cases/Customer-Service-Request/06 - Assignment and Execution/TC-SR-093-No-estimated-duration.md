---
tc_id: TC-SR-093
title: Verify no estimated duration
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-056
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Estimate | None |
| Actual elapsed | 30 minutes |

## Preconditions

- Offer submitted without duration.
- Job in progress.

## Steps

1. Open the test order or relevant configuration and verify the baseline: estimate = None, actual elapsed = 30 minutes.
2. Open tracking.
3. Inspect work timing section.
4. Compare the resulting assigned provider and current job stage with the initial test data and the expected outcome below.

## Expected Result

- Actual elapsed time shown.
- No platform-generated estimate appears.
