---
tc_id: TC-SR-027
title: Verify additional offers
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
| Offer A | 200 SAR |
| Offer B | 250 SAR |

## Preconditions

- Request OFFERS_RECEIVED with one offer.
- Second provider eligible.

## Steps

1. Submit second offer.
2. Refresh customer offers.
3. Check status and count.
4. Open each offer and compare the provider identity and price.

## Expected Result

- Both offers appear.
- Count increases to two.
- Status remains OFFERS_RECEIVED.
- The two offers remain distinct at 200 and 250 SAR; neither is automatically accepted.
