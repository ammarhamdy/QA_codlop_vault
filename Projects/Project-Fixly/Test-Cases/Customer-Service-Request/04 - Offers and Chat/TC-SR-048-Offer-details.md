---
tc_id: TC-SR-048
title: Verify offer details
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §9
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Offer | 200 SAR |
| ETA | 30 min |
| Provider | AC specialist |
| Rating | 4.5 |
| Note | Parts excluded |

## Preconditions

- Customer has received offer with populated provider profile.

## Steps

1. Open offer list.
2. Select offer.
3. Compare price, provider identity, rating, service count, proximity and notes with fixture.
4. Compare the offer details against the provider's submitted offer and profile.

## Expected Result

- Offer displays correct data subject to privacy policy.
- No fields are mixed with another provider.
- The price, ETA, rating and parts-excluded note correspond to the same provider.
