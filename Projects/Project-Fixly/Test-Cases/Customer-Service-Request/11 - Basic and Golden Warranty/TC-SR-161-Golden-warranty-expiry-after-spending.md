---
tc_id: TC-SR-161
title: Verify golden warranty expiry after spending
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-038
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Golden held | 25 SAR |
| Claim payout | 10 SAR |
| Split | 50/50 |

## Preconditions

- Claim resolved with 10 SAR spent.
- Equal split configured.

## Steps

1. Open the test order or relevant configuration and verify the baseline: golden held = 25 SAR, claim payout = 10 SAR, split = 50/50.
2. Verify claim payout.
3. Advance to expiry.
4. Inspect remaining distribution.
5. Compare the resulting warranty or guarantee record and relevant financial entries with the initial test data and the expected outcome below.

## Expected Result

- Only remaining 15 SAR distributed.
- 7.50 SAR each under configured equal split.
