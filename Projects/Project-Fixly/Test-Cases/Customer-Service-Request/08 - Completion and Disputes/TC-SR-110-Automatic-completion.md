---
tc_id: TC-SR-110
title: Verify automatic completion
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-043
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Window | 48 hours |
| Response | None |

## Preconditions

- Completion requested.
- No dispute.
- Auto completion enabled.

## Steps

1. Open the test order or relevant configuration and verify the baseline: window = 48 hours, response = None.
2. Advance clock to just before deadline.
3. Check status.
4. Advance past deadline.
5. Inspect customer and server records.
6. Compare the resulting order status and completion or dispute record with the initial test data and the expected outcome below.

## Expected Result

- Status COMPLETED automatically.
- completed_by=SYSTEM.
- Auto-completed label displayed.
