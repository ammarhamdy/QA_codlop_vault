---
tc_id: TC-SR-091
title: Verify start work
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §12
tags:
- test-case
- regression
- positive
- smoke
---

## Test Data

| Field | Value |
|---|---|
| Initial status | PROVIDER_ARRIVED |

## Preconditions

- Provider arrived at service address.

## Steps

1. Open the test order or relevant configuration and verify the baseline: initial status = PROVIDER_ARRIVED.
2. Tap Start Work.
3. Refresh customer tracking.
4. Observe elapsed time.
5. Compare the resulting assigned provider and current job stage with the initial test data and the expected outcome below.

## Expected Result

- Status IN_PROGRESS.
- Start timestamp recorded.
- Elapsed work time displayed.
