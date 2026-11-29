---
tc_id: TC-SR-090
title: Verify provider arrival
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §12
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Initial status | PROVIDER_ON_THE_WAY |

## Preconditions

- Provider travelling on confirmed job.

## Steps

1. Open the test order or relevant configuration and verify the baseline: initial status = PROVIDER_ON_THE_WAY.
2. Mark Arrived as provider.
3. Refresh customer tracking.
4. Inspect current and previous stage times.
5. Compare the resulting assigned provider and current job stage with the initial test data and the expected outcome below.

## Expected Result

- Status PROVIDER_ARRIVED.
- Arrival timestamp stored.
- Past stage shown with clock time.
