---
tc_id: TC-SR-025
title: Verify no eligible provider
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — EC-010; §8
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Eligible providers | 0 |
| Offer window | Configured duration |

## Preconditions

- All nearby providers unavailable or unmatched.

## Steps

1. Publish valid request.
2. Observe tracking until deadline.
3. Open request details.
4. Check the customer offer list at the end of the configured window.

## Expected Result

- No fabricated offers appear.
- Request becomes NO_OFFERS at deadline.
- The list contains zero offers and the request is NO_OFFERS.
