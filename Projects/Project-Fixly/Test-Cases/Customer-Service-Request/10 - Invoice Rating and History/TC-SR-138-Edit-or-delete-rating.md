---
tc_id: TC-SR-138
title: Verify edit or delete rating
priority: Medium
status: Needs clarification
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §15
tags:
- test-case
- regression
- positive
- needs-clarification
---

## Test Data

| Field | Value |
|---|---|
| Existing rating | 4 stars |
| New value | 2 stars |

## Preconditions

- Completed order with submitted rating.

## Steps

1. Open the test order or relevant configuration and verify the baseline: existing rating = 4 stars, new value = 2 stars.
2. Open existing rating.
3. Attempt edit.
4. Attempt delete.
5. Inspect stored rating.
6. Compare the resulting order details and invoice or rating record with the initial test data and the expected outcome below.

## Expected Result

- Pending: confirm whether edit/delete allowed and applicable time limits.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
