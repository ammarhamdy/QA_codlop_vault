---
tc_id: TC-SR-026
title: Verify first offer
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §8; BR-040
tags:
- test-case
- regression
- positive
- smoke
---

## Test Data

| Field | Value |
|---|---|
| Offer | 200 SAR |
| ETA | 30 minutes |

## Preconditions

- Request PENDING.
- Eligible provider notified.

## Steps

1. Open request as provider.
2. Submit offer with price and ETA.
3. Refresh customer tracking.
4. Open the received offer and compare its price and ETA with Test Data.

## Expected Result

- Status becomes OFFERS_RECEIVED.
- Offer appears.
- No separate provider acceptance step required.
- The first offer displays 200 SAR and 30 minutes and changes the request to OFFERS_RECEIVED.
