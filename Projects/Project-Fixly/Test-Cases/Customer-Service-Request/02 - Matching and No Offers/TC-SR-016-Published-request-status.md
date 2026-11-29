---
tc_id: TC-SR-016
title: Verify published request status
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §8; BR-039
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Request | AC Repair ASAP |
| Offers | 0 |

## Preconditions

- Eligible provider exists.
- No provider submits an offer.

## Steps

1. Submit valid request.
2. Open tracking screen.
3. Check status, radar and provider count.
4. Observe remaining time.
5. Confirm the request identifier in My Requests matches the tracking screen.

## Expected Result

- Status is PENDING.
- Radar, notified-provider count and remaining time are displayed.
- The displayed count refers to notified providers, not received offers.
