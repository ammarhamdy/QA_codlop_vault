---
tc_id: TC-SR-158
title: Verify concurrent dispute and warranty claim
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — EC-044
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Dispute | Open |
| Warranty claim | Same order |

## Preconditions

- Order eligible for warranty claim and dispute scenario.

## Steps

1. Open the test order or relevant configuration and verify the baseline: dispute = Open, warranty claim = Same order.
2. Open dispute.
3. Submit warranty claim for same issue.
4. Inspect admin handling sequence.
5. Compare the resulting warranty or guarantee record and relevant financial entries with the initial test data and the expected outcome below.

## Expected Result

- Dispute handled first per EC-044.
- No conflicting simultaneous resolution.
