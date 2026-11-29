---
tc_id: TC-SR-039
title: Verify provider schedule conflict
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — SCH-05
tags:
- test-case
- regression
- negative
---

## Test Data

| Field | Value |
|---|---|
| Confirmed job | 2–4 PM |
| Travel buffer | 60 min |
| New job | 4–6 PM |

## Preconditions

- Provider has confirmed appointment.
- Matching scheduled request exists.

## Steps

1. Open new request as provider.
2. Attempt to submit offer for conflicting slot.
3. Inspect schedule.
4. Compare the new slot with the existing job end time plus travel buffer.

## Expected Result

- Conflicting offer is blocked.
- Existing appointment remains unchanged.
- The 4–6 PM offer conflicts with the required buffer after the 2–4 PM job.
