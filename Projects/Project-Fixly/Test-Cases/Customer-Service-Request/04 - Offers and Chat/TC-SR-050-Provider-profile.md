---
tc_id: TC-SR-050
title: Verify provider profile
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
| Provider | Provider A |
| Offer | 200 SAR |

## Preconditions

- Customer received offer from A.

## Steps

1. Open offer details.
2. Select View Profile.
3. Compare profile name and type with offer.
4. Compare the opened profile identity with the offer owner.

## Expected Result

- Profile belongs to Provider A.
- No unrelated provider details appear.
- The profile belongs to Provider A, not another bidder.
