---
tc_id: TC-SR-057
title: Verify withdrawn offer
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — EC-013; BR-010
tags:
- test-case
- regression
- negative
---

## Test Data

| Field | Value |
|---|---|
| Offer | 200 SAR |
| Status | WITHDRAWN |

## Preconditions

- Customer has offer open.
- Provider can withdraw.

## Steps

1. Withdraw offer as provider.
2. Attempt acceptance from customer stale screen.
3. Refresh offer list.
4. Inspect the request after attempting acceptance from the stale screen.

## Expected Result

- Withdrawn offer cannot be accepted.
- Request not confirmed against it.
- The withdrawn offer is not accepted or used for checkout.
