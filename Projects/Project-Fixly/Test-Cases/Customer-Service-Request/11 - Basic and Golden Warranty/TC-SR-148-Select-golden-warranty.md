---
tc_id: TC-SR-148
title: Verify select golden warranty
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-031–032
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Golden price | 50 SAR |
| Duration | 30 days |

## Preconditions

- Golden enabled.
- Accepted offer unpaid.

## Steps

1. Open the test order or relevant configuration and verify the baseline: golden price = 50 SAR, duration = 30 days.
2. Open checkout.
3. Select golden warranty.
4. Inspect price and duration.
5. Pay and open invoice.
6. Compare the resulting warranty or guarantee record and relevant financial entries with the initial test data and the expected outcome below.

## Expected Result

- Warranty price and duration displayed.
- Separate invoice line recorded.
