---
tc_id: TC-SR-125
title: Verify provider cancellation
priority: High
status: Needs clarification
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — EC-018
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
| Actor | Provider |

## Preconditions

- Confirmed paid job.
- Provider unable to attend.

## Steps

1. Open the test order or relevant configuration and verify the baseline: paid = 200 SAR, actor = Provider.
2. Attempt cancellation as provider.
3. Inspect customer notification and order options.
4. Check payment state.
5. Compare the resulting order status, payment and refund records with the initial test data and the expected outcome below.

## Expected Result

- Pending: confirm replacement, refund and provider compensation/penalty policy.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
