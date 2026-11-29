---
tc_id: TC-SR-114
title: Verify resolve dispute
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §20
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Decision | Release earnings (approved test resolution) |

## Preconditions

- Open dispute.
- Authorized admin.
- Funds frozen.

## Steps

1. Open the test order or relevant configuration and verify the baseline: decision = Release earnings (approved test resolution).
2. Open dispute.
3. Record decision and reason.
4. Confirm resolution.
5. Inspect dispute and ledger.
6. Compare the resulting order status and completion or dispute record with the initial test data and the expected outcome below.

## Expected Result

- Decision recorded.
- Dispute closed.
- Approved financial effects applied once.
