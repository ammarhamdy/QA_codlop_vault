---
tc_id: TC-SR-123
title: Verify cancel during work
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
| Stage | IN_PROGRESS |

## Preconditions

- Provider started work.

## Steps

1. Open the test order or relevant configuration and verify the baseline: paid = 200 SAR, stage = IN_PROGRESS.
2. Attempt cancellation as customer.
3. Record required approval and displayed amount.
4. Inspect financial records.
5. Compare the resulting order status, payment and refund records with the initial test data and the expected outcome below.

## Expected Result

- Pending: confirm work-stage cancellation eligibility and refund/compensation.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
