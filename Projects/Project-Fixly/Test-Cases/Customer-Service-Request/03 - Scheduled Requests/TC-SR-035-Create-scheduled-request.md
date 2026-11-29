---
tc_id: TC-SR-035
title: Verify create scheduled request
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §8A
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Service | Plumbing |
| Appointment | Tomorrow 4–6 PM |

## Preconditions

- Scheduling enabled.
- Date and window valid.

## Steps

1. Select service.
2. Enter problem and address.
3. Choose scheduled request and appointment.
4. Review and submit.
5. Open the submitted request and compare the appointment with Test Data.

## Expected Result

- Request published with selected appointment.
- Providers can offer availability for that time.
- The request stores tomorrow's 4–6 PM appointment and is published for offers.
