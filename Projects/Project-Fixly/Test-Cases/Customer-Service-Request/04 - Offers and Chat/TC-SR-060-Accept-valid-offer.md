---
tc_id: TC-SR-060
title: Verify accept valid offer
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §9–11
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
| Status | SUBMITTED |

## Preconditions

- Customer owns request with two valid offers.

## Steps

1. Open selected offer.
2. Tap Accept and confirm.
3. Open checkout.
4. Attempt acceptance of other offer.
5. Inspect the other offers after accepting the selected one.

## Expected Result

- Request transitions OFFER_SELECTED then AWAITING_PAYMENT.
- Only selected offer is payable.
- The request enters AWAITING_PAYMENT after selection; other offers cannot be accepted for the same request.
