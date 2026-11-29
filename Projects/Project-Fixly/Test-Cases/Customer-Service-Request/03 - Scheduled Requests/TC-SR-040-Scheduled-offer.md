---
tc_id: TC-SR-040
title: Verify scheduled offer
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
| Appointment | Tomorrow 4–6 PM |
| Offer | 220 SAR |

## Preconditions

- Scheduled request published.
- Provider available.

## Steps

1. Submit offer confirming availability.
2. Open offer as customer.
3. Inspect appointment and arrival information.
4. Open the received offer on the customer account.

## Expected Result

- Offer confirms availability at selected appointment instead of immediate ETA.
- The offer shows availability for the selected appointment rather than an immediate-arrival ETA.
