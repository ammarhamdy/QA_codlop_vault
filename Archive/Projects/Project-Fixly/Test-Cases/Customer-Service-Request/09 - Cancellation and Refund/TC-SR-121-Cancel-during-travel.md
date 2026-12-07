---
tc_id: TC-SR-121
title: Verify cancel during travel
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
| Stage | PROVIDER_ON_THE_WAY |

## Preconditions

- Provider travelling on paid job.

## Steps

1. Open the test order or relevant configuration and verify the baseline: paid = 200 SAR, stage = PROVIDER_ON_THE_WAY.
2. Open customer tracking.
3. Attempt cancellation.
4. Record policy and proposed refund.
5. Inspect order and ledger.
6. Compare the resulting order status, payment and refund records with the initial test data and the expected outcome below.

## Expected Result

- Pending: confirm travel-stage cancellation fees, refund and compensation.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
