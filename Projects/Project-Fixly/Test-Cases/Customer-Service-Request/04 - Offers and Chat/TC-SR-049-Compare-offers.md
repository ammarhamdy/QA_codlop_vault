---
tc_id: TC-SR-049
title: Verify compare offers
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — CUS-033; §9
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Offers | 180/200/250 SAR |
| ETA | 45/30/15 min |

## Preconditions

- Three distinct providers submitted active offers.

## Steps

1. Open offers list.
2. Select Compare Offers.
3. Inspect each provider column.
4. Compare each column with its original offer.

## Expected Result

- All three offers display correct price and ETA.
- Provider information remains associated with correct offer.
- Prices 180, 200 and 250 SAR and their respective ETAs are not mixed across providers.
