---
tc_id: TC-SR-124
title: Verify cancel after paid additional cost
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
| Original paid | 200 SAR |
| Extra paid | 100 SAR |

## Preconditions

- Job IN_PROGRESS.
- Extra payment verified.

## Steps

1. Open the test order or relevant configuration and verify the baseline: original paid = 200 SAR, extra paid = 100 SAR.
2. Attempt cancellation.
3. Inspect breakdown for original and extra amounts.
4. Record resulting financial state.
5. Compare the resulting order status, payment and refund records with the initial test data and the expected outcome below.

## Expected Result

- Pending: confirm treatment of paid extra, refund and compensation.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
