---
tc_id: TC-SR-032
title: Verify cancel pending request
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §8
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Request status | PENDING |
| Offers | 0 |

## Preconditions

- Customer owns unpaid request.

## Steps

1. Open tracking.
2. Select Cancel.
3. Confirm cancellation.
4. Check My Requests.
5. Check the request's payment history after cancellation.

## Expected Result

- Status CANCELLED.
- No cancellation fee or payment charge.
- The unpaid request is CANCELLED with no cancellation charge.
