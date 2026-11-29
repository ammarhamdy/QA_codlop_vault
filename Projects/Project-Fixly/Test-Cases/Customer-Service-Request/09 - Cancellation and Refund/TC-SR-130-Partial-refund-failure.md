---
tc_id: TC-SR-130
title: Verify partial refund failure
priority: High
status: Needs clarification
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — EC-027
tags:
- test-case
- regression
- negative
- needs-clarification
---

## Test Data

| Field | Value |
|---|---|
| Approved refund | 100 SAR |
| Successful portion | 60 SAR |
| Failed | 40 SAR |

## Preconditions

- Sandbox supports partial refund failure.

## Steps

1. Open the test order or relevant configuration and verify the baseline: approved refund = 100 SAR, successful portion = 60 SAR, failed = 40 SAR.
2. Execute refund portions.
3. Simulate failure for 40 SAR.
4. Inspect gateway and ledger.
5. Open refund status.
6. Compare the resulting order status, payment and refund records with the initial test data and the expected outcome below.

## Expected Result

- Failed portion not marked successful.
- Only verified amount recorded as refunded.
- Recovery policy needs detail.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
