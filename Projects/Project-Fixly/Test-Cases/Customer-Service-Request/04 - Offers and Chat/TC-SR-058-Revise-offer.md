---
tc_id: TC-SR-058
title: Verify revise offer
priority: Medium
status: Needs clarification
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-008; EC-015
tags:
- test-case
- regression
- positive
- needs-clarification
---

## Test Data

| Field | Value |
|---|---|
| Original price | 200 SAR |
| Revised price | 220 SAR |

## Preconditions

- Offer revision enabled by approved policy.
- Offer not accepted.

## Steps

1. Open offer as provider.
2. Revise price and save.
3. Refresh customer offer.
4. Inspect revision history.
5. Compare the original and revised offer records.

## Expected Result

- Latest permitted price displayed.
- Revision history retained.
- Price validated against configured bounds.
- If editing is enabled, the revision history is retained and the current price is revalidated before payment.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
