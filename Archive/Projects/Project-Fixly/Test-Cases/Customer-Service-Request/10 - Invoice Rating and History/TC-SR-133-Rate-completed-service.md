---
tc_id: TC-SR-133
title: Verify rate completed service
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-024; §15
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Rating | 4 stars |
| Comment | Good repair |

## Preconditions

- Customer owns COMPLETED order.
- Rating available.

## Steps

1. Open the test order or relevant configuration and verify the baseline: rating = 4 stars, comment = Good repair.
2. Open rating screen.
3. Select 4 stars and enter comment.
4. Submit.
5. Reopen order rating.
6. Compare the resulting order details and invoice or rating record with the initial test data and the expected outcome below.

## Expected Result

- Rating saved against completed order and correct provider.
