---
tc_id: TC-SR-054
title: Verify custom estimated duration
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-058
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Custom duration | 2 hours |
| Price | 200 SAR |

## Preconditions

- Eligible provider has request.

## Steps

1. Enable expected duration.
2. Choose custom value 2 and unit hours.
3. Submit offer.
4. Open customer details.
5. Open the customer offer and inspect the duration label.

## Expected Result

- Two-hour duration appears as estimate, not guaranteed completion time.
- Two hours is shown as an estimate, not a guaranteed completion time.
