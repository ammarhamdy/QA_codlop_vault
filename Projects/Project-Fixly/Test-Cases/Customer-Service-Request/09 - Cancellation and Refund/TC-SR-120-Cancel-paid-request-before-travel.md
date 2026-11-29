---
tc_id: TC-SR-120
title: Verify cancel paid request before travel
priority: High
status: Needs clarification
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §19
tags:
- test-case
- regression
- positive
- needs-clarification
---

## Test Data

| Field | Value |
|---|---|
| Paid | 200 SAR |
| Stage | Confirmed before travel |

## Preconditions

- Paid job.
- Provider has not started travel.

## Steps

1. Open the test order or relevant configuration and verify the baseline: paid = 200 SAR, stage = Confirmed before travel.
2. Open customer request.
3. Attempt cancellation.
4. Record displayed policy and amount.
5. Inspect order and ledger.
6. Compare the resulting order status, payment and refund records with the initial test data and the expected outcome below.

## Expected Result

- Pending: confirm cancellation approval, refund and compensation before travel.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
