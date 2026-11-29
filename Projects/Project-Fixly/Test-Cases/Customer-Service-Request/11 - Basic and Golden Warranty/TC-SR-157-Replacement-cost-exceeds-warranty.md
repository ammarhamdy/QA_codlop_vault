---
tc_id: TC-SR-157
title: Verify replacement cost exceeds warranty
priority: High
status: Needs clarification
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — EC-042; DEC-047
tags:
- test-case
- regression
- negative
- needs-clarification
---

## Test Data

| Field | Value |
|---|---|
| Held warranty | 50 SAR |
| Replacement cost | 100 SAR |

## Preconditions

- Approved claim.
- Original provider refuses.
- Replacement required.

## Steps

1. Open the test order or relevant configuration and verify the baseline: held warranty = 50 SAR, replacement cost = 100 SAR.
2. Enter replacement cost.
3. Inspect proposed funding and original provider balance.
4. Record shortfall handling.
5. Compare the resulting warranty or guarantee record and relevant financial entries with the initial test data and the expected outcome below.

## Expected Result

- Pending: confirm DEC-047 proposal to deduct 50 SAR shortfall from original provider and platform covers remainder if insufficient.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
