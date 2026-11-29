---
tc_id: TC-SR-053
title: Verify optional duration disabled
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-056
tags:
- test-case
- regression
- negative
---

## Test Data

| Field | Value |
|---|---|
| Expected duration | Off |

## Preconditions

- Eligible provider has new request.

## Steps

1. Open offer form.
2. Inspect duration control.
3. Submit valid offer without enabling duration.
4. Open offer as customer.
5. Submit the offer without enabling expected duration and open it as customer.

## Expected Result

- Duration off by default with no preselection.
- No estimated work duration shown to customer.
- No default work duration is stored or displayed.
