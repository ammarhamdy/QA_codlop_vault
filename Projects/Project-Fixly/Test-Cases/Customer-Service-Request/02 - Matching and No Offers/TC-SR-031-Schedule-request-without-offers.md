---
tc_id: TC-SR-031
title: Verify schedule request without offers
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §8
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Request status | NO_OFFERS |
| New appointment | Tomorrow 4–6 PM |

## Preconditions

- Scheduling enabled.
- Appointment within configured limits.

## Steps

1. Open request.
2. Select Schedule.
3. Choose valid date and time.
4. Review appointment details.
5. Compare the selected appointment with the review details.

## Expected Result

- Scheduling path opens.
- Selected date and time appear in review.
- The scheduled date and 4–6 PM window are retained in the scheduling flow.
