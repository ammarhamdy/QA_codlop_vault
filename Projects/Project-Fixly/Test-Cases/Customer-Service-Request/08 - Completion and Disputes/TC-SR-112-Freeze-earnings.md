---
tc_id: TC-SR-112
title: Verify freeze earnings
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — AC-Setting-08
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Provider pending earnings | Configured order amount |

## Preconditions

- Completion requested.
- Relevant earnings pending.

## Steps

1. Open the test order or relevant configuration and verify the baseline: provider pending earnings = Configured order amount.
2. Record pending and available balances.
3. Open dispute as customer.
4. Inspect ledger and balances.
5. Compare the resulting order status and completion or dispute record with the initial test data and the expected outcome below.

## Expected Result

- Relevant earnings frozen until decision.
- Frozen amount not available for withdrawal.
