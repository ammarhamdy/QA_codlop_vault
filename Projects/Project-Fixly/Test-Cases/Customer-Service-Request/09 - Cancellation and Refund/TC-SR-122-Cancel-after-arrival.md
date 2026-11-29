---
tc_id: TC-SR-122
title: Verify cancel after arrival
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
| Stage | PROVIDER_ARRIVED |

## Preconditions

- Provider arrived but work not started.

## Steps

1. Open the test order or relevant configuration and verify the baseline: paid = 200 SAR, stage = PROVIDER_ARRIVED.
2. Open request.
3. Attempt cancellation.
4. Inspect displayed charges and resulting status.
5. Compare the resulting order status, payment and refund records with the initial test data and the expected outcome below.

## Expected Result

- Pending: confirm arrival-stage cancellation and financial allocation.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
