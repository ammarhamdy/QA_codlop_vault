---
tc_id: TC-SR-140
title: Verify request privacy
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §36
tags:
- test-case
- regression
- negative
- proposed
- proposed-test
---

## Test Data

| Field | Value |
|---|---|
| Accounts | Customer A and B |
| Order owner | B |

## Preconditions

- Both accounts active.
- Authorized security test access.

## Steps

1. Open the test order or relevant configuration and verify the baseline: accounts = Customer A and B, order owner = B.
2. Log in as A.
3. Attempt to open B order using known test identifier.
4. Inspect response.
5. Compare the resulting order details and invoice or rating record with the initial test data and the expected outcome below.

## Expected Result

- Proposed security check: access denied.
- No private order data disclosed.
