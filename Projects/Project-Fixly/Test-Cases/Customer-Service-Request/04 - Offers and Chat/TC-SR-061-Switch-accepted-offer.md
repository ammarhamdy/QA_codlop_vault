---
tc_id: TC-SR-061
title: Verify switch accepted offer
priority: Medium
status: Needs clarification
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §9–11
tags:
- test-case
- regression
- positive
- needs-clarification
---

## Test Data

| Field | Value |
|---|---|
| Accepted offer | 200 SAR |
| Alternative | 180 SAR |

## Preconditions

- Request AWAITING_PAYMENT.
- No payment made.

## Steps

1. Return from checkout.
2. Open alternative offer.
3. Attempt to accept.
4. Inspect original selection.
5. Record the selected offer ID and whether a different checkout can be created.

## Expected Result

- Pending: confirm reversal and alternative selection policy.
- Switching policy is unresolved; do not assume the first offer can be replaced.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
