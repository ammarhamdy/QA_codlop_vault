---
tc_id: TC-SR-149
title: Verify decline golden warranty
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-031
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Golden price | 50 SAR |
| Selection | No |

## Preconditions

- Golden enabled.
- Accepted offer unpaid.

## Steps

1. Open the test order or relevant configuration and verify the baseline: golden price = 50 SAR, selection = No.
2. Open checkout.
3. Leave warranty unselected.
4. Complete payment.
5. Inspect invoice.
6. Compare the resulting warranty or guarantee record and relevant financial entries with the initial test data and the expected outcome below.

## Expected Result

- Golden price not added.
- Mandatory basic guarantee still applies.
