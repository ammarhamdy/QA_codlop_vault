---
tc_id: TC-SR-152
title: Verify valid warranty claim
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-034
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Fault | Same AC cooling issue |
| Claim | Day 10 |

## Preconditions

- Completed paid order.
- Golden warranty active.

## Steps

1. Open the test order or relevant configuration and verify the baseline: fault = Same AC cooling issue, claim = Day 10.
2. Open warranty details.
3. Submit claim with description and evidence.
4. Open admin claim list.
5. Compare the resulting warranty or guarantee record and relevant financial entries with the initial test data and the expected outcome below.

## Expected Result

- Claim submitted for review and linked to original order.
- No automatic approval assumed.
