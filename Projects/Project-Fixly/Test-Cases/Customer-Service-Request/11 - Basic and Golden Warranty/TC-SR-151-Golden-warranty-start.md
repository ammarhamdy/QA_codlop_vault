---
tc_id: TC-SR-151
title: Verify golden warranty start
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §17B
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Golden duration | 30 days |
| Completion | Day 0 |

## Preconditions

- Paid order includes golden warranty.
- Job in progress.

## Steps

1. Open the test order or relevant configuration and verify the baseline: golden duration = 30 days, completion = Day 0.
2. Submit completion request.
3. Confirm as customer.
4. Inspect warranty start and expiry.
5. Compare the resulting warranty or guarantee record and relevant financial entries with the initial test data and the expected outcome below.

## Expected Result

- Warranty starts at COMPLETED, not payment or completion request.
- Expiry reflects configured duration.
