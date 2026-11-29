---
tc_id: TC-SR-089
title: Verify provider on the way
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §12; BR-057
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Initial status | Confirmed/assigned |
| Action | On the way |

## Preconditions

- Paid job confirmed.
- Provider authorized to execute.

## Steps

1. Open the test order or relevant configuration and verify the baseline: initial status = Confirmed/assigned, action = On the way.
2. Open job as provider.
3. Mark On the way.
4. Refresh customer tracking.
5. Inspect stage time.
6. Compare the resulting assigned provider and current job stage with the initial test data and the expected outcome below.

## Expected Result

- Status PROVIDER_ON_THE_WAY.
- Current stage elapsed time and timestamp recorded.
