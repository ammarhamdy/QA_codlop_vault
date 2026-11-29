---
tc_id: TC-SR-046
title: Verify previous provider
priority: Medium
status: Needs clarification
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — SCH-09; DEC-041
tags:
- test-case
- regression
- positive
- needs-clarification
---

## Test Data

| Field | Value |
|---|---|
| Previous provider | Provider A |
| Other provider | Provider B |

## Preconditions

- Customer completed prior job with A.
- Scheduled request prepared.

## Steps

1. Select previous-provider option.
2. Publish request.
3. Observe recipients before and after proposed exclusive window.
4. Record which providers receive the request and when.

## Expected Result

- Pending: confirm exclusive routing and duration before evaluating.
- The exclusive routing period and fallback behavior require approval before Pass/Fail.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
