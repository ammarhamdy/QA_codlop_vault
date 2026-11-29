---
tc_id: TC-SR-041
title: Verify confirm appointment
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §8A; SCH-10
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Appointment | Tomorrow 4–6 PM |
| Offer | 220 SAR |

## Preconditions

- Valid scheduled offer.
- Sandbox payment available.
- Current payment flow adopted.

## Steps

1. Accept offer.
2. Complete verified payment.
3. Open appointment details.
4. Open the confirmed appointment card after verified payment.

## Expected Result

- Status SCHEDULED.
- Confirmed appointment card shows selected date and time.
- The confirmed appointment matches the accepted scheduled offer and status is SCHEDULED.
