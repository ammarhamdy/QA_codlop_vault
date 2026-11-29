---
tc_id: TC-SR-066
title: Verify hide phone number
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — AC-Setting-09
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Phone | 0551234567 (test) |
| Masking | Enabled |

## Preconditions

- Chat available before payment.
- Admin masking configured.

## Steps

1. Send test phone number in chat.
2. Inspect recipient view.
3. Open chat as authorized admin.
4. Compare the message in the recipient view and authorized admin view.

## Expected Result

- Number masked for other party.
- Admin can see original with flag as configured.
- With masking enabled, the phone is hidden from the other party before payment and visible to authorized admin with the specified indicator.
