---
tc_id: TC-SR-156
title: Verify replacement technician
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-036
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Held warranty | 50 SAR |
| Replacement cost | 40 SAR |

## Preconditions

- Approved claim.
- Original provider refuses visit.

## Steps

1. Open the test order or relevant configuration and verify the baseline: held warranty = 50 SAR, replacement cost = 40 SAR.
2. Record refusal.
3. Assign replacement as admin.
4. Complete repair and record payout.
5. Compare the resulting warranty or guarantee record and relevant financial entries with the initial test data and the expected outcome below.

## Expected Result

- Replacement paid from held warranty.
- Payout linked to original claim/provider.
- Remaining 10 SAR retained for applicable distribution.
