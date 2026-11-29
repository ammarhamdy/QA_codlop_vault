---
tc_id: TC-SR-113
title: Verify review dispute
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
| Dispute | Open |
| Admin | Authorized reviewer |

## Preconditions

- Disputed order has payment, chat and evidence.

## Steps

1. Open the test order or relevant configuration and verify the baseline: dispute = Open, admin = Authorized reviewer.
2. Open dispute in admin.
3. Review linked order and payment.
4. Inspect timeline, attachments and chat.
5. Compare the resulting order status and completion or dispute record with the initial test data and the expected outcome below.

## Expected Result

- Correct order evidence accessible to authorized reviewer.
- Chat access follows permission and audit rules.
