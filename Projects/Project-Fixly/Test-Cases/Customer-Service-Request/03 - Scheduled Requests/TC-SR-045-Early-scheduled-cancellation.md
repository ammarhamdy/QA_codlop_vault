---
tc_id: TC-SR-045
title: Verify early scheduled cancellation
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — SCH-07
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Appointment | 48 hours away |
| Free cutoff | 24 hours |

## Preconditions

- Paid scheduled request.
- Free cancellation rule configured.

## Steps

1. Open appointment.
2. Select Cancel.
3. Confirm before cutoff.
4. Inspect cancellation and financial details.
5. Compare the cancellation charge with the configured free cutoff.

## Expected Result

- Cancellation is free under configured rule.
- No cancellation penalty applied.
- The appointment is 48 hours away, outside the 24-hour charge cutoff, so no cancellation fee applies under the adopted rule.
