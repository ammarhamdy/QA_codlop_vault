---
tc_id: TC-SR-154
title: Verify expired warranty claim
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-034
tags:
- test-case
- regression
- negative
---

## Test Data

| Field | Value |
|---|---|
| Warranty duration | 30 days |
| Claim | Day 31 |

## Preconditions

- Completed order.
- Golden warranty expired.

## Steps

1. Open the test order or relevant configuration and verify the baseline: warranty duration = 30 days, claim = Day 31.
2. Open warranty details.
3. Attempt new claim.
4. Inspect result.
5. Compare the resulting warranty or guarantee record and relevant financial entries with the initial test data and the expected outcome below.

## Expected Result

- Expired warranty claim not permitted.
