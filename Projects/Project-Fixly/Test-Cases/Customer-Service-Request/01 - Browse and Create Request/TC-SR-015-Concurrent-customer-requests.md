---
tc_id: TC-SR-015
title: Verify concurrent customer requests
priority: Medium
status: Needs clarification
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — ADM-22
tags:
- test-case
- regression
- positive
- needs-clarification
---

## Test Data

| Field | Value |
|---|---|
| Existing requests | PENDING and IN_PROGRESS |
| New service | Plumbing |

## Preconditions

- Customer has open requests.
- Open-request limit setting available.

## Steps

1. Record the configured open-request limit and the statuses of existing requests.
2. Create valid requests until the configured limit is reached.
3. Attempt to submit one more Plumbing request.
4. Repeat with existing requests in different lifecycle statuses.

## Expected Result

- Blocked: confirm which statuses count toward the limit and the default value.
- Confirm the required behavior and message when the customer reaches the limit.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
