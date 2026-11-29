---
tc_id: TC-SR-034
title: Verify edit after offers
priority: Medium
status: Needs clarification
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §8
tags:
- test-case
- regression
- positive
- needs-clarification
---

## Test Data

| Field | Value |
|---|---|
| Request status | OFFERS_RECEIVED |
| Offer | 200 SAR |

## Preconditions

- Customer owns request with active offer.

## Steps

1. Open request details.
2. Attempt to edit problem description.
3. Check existing offer and request status.
4. Compare the original offer ID, price and status before and after the attempted edit.

## Expected Result

- Pending: confirm whether editing is allowed and how existing offers are handled.
- Do not assume existing offers are retained or invalidated until the edit policy is approved.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
