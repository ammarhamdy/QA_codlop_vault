---
tc_id: TC-SR-115
title: Verify dispute and completion race
priority: High
status: Needs clarification
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §14
tags:
- test-case
- regression
- positive
- needs-clarification
---

## Test Data

| Field | Value |
|---|---|
| Deadline | 12:00 |
| Dispute submission | 12:00 |

## Preconditions

- Completion requested.
- Test clock and concurrent execution available.

## Steps

1. Open the test order or relevant configuration and verify the baseline: deadline = 12:00, dispute submission = 12:00.
2. Submit dispute at deadline while auto completion runs.
3. Inspect final status and ledger.
4. Compare the resulting order status and completion or dispute record with the initial test data and the expected outcome below.

## Expected Result

- Pending: confirm operation priority and financial handling at exact deadline.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
