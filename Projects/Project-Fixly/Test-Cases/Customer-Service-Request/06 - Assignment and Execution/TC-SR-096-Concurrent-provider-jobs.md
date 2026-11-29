---
tc_id: TC-SR-096
title: Verify concurrent provider jobs
priority: High
status: Needs clarification
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — DEC concurrent jobs
tags:
- test-case
- regression
- positive
- needs-clarification
---

## Test Data

| Field | Value |
|---|---|
| Current job | IN_PROGRESS |
| New request | Matching AC request |

## Preconditions

- Provider executing paid job.
- New matching request published.

## Steps

1. Open the test order or relevant configuration and verify the baseline: current job = IN_PROGRESS, new request = Matching AC request.
2. Check new request notification.
3. Attempt to submit offer if visible.
4. Inspect both jobs.
5. Compare the resulting assigned provider and current job stage with the initial test data and the expected outcome below.

## Expected Result

- Pending: confirm concurrent request receipt, offer submission and execution policy.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
