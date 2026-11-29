---
tc_id: TC-SR-160
title: Verify golden warranty expiry without claim
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-037; BR-065
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Golden held | 25 SAR |
| Split | 50/50 |

## Preconditions

- Warranty active.
- No claim.
- Equal split configured.

## Steps

1. Open the test order or relevant configuration and verify the baseline: golden held = 25 SAR, split = 50/50.
2. Advance clock beyond warranty expiry.
3. Inspect distribution ledger.
4. Compare the resulting warranty or guarantee record and relevant financial entries with the initial test data and the expected outcome below.

## Expected Result

- 12.50 SAR allocated to provider and 12.50 SAR to platform.
