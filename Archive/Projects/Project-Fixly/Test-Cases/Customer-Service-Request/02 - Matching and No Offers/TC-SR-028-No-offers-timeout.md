---
tc_id: TC-SR-028
title: Verify no offers timeout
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
| Offer count | 0 |
| Window | Configured duration |

## Preconditions

- Request PENDING.
- No provider submits offer.

## Steps

1. Wait until offer window expires.
2. Open tracking screen.
3. Inspect available actions.
4. Check the request before and after the configured deadline.

## Expected Result

- Status NO_OFFERS.
- Extend, edit, schedule and cancel actions available.
- The request stays PENDING before expiry when no offer exists, then becomes NO_OFFERS.
