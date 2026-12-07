---
tc_id: TC-SR-162
title: Verify warranty settings change
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-033; BR-067
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Original golden | 25 SAR/30 days |
| New | 50 SAR/60 days |

## Preconditions

- Paid order with original guarantee snapshot.
- Admin authorized.

## Steps

1. Open the test order or relevant configuration and verify the baseline: original golden = 25 SAR/30 days, new = 50 SAR/60 days.
2. Record old guarantee settings.
3. Change price, duration and distribution.
4. Inspect old order.
5. Pay new eligible order.
6. Compare the resulting warranty or guarantee record and relevant financial entries with the initial test data and the expected outcome below.

## Expected Result

- Old order retains payment-time settings.
- New order uses updated settings.
