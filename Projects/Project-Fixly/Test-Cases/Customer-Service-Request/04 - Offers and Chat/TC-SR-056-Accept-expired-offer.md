---
tc_id: TC-SR-056
title: Verify accept expired offer
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — EC-012; BR-010
tags:
- test-case
- regression
- negative
---

## Test Data

| Field | Value |
|---|---|
| Offer | 200 SAR |
| Status | EXPIRED |

## Preconditions

- Customer has active offer initially.

## Steps

1. Open offer details.
2. Wait until expiry.
3. Attempt acceptance without refreshing.
4. Check request state.
5. Refresh the offer after attempting acceptance.

## Expected Result

- Expired offer cannot be accepted.
- No payment confirmation created.
- The expired offer cannot become the accepted offer.
