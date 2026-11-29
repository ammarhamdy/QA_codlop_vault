---
tc_id: TC-SR-129
title: Verify approved refund
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §16; BR-017
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Paid | 200 SAR |
| Approved refund | 50 SAR |

## Preconditions

- Admin-approved refund.
- Sandbox ready.
- Original invoice exists.

## Steps

1. Open the test order or relevant configuration and verify the baseline: paid = 200 SAR, approved refund = 50 SAR.
2. Execute approved refund.
3. Wait for gateway verification.
4. Inspect ledger and invoice history.
5. Compare the resulting order status, payment and refund records with the initial test data and the expected outcome below.

## Expected Result

- Refund movement recorded.
- Credit note issued.
- Original invoice retained.
