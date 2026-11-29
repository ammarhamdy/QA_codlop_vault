---
tc_id: TC-SR-033
title: Verify all offers expire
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
| Offers | 2 |
| Status | Both expired |

## Preconditions

- Request OFFERS_RECEIVED.
- No offer accepted.

## Steps

1. Wait for both offers to expire.
2. Refresh offers and tracking.
3. Record status and available actions.
4. Record whether expired offers remain visible and whether acceptance is blocked.

## Expected Result

- Pending: confirm EXPIRED versus NO_OFFERS transition and available actions.
- Acceptance of an expired offer is not permitted; the resulting request status requires clarification.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
