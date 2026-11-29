---
tc_id: TC-SR-017
title: Verify specialty matching
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-005
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Provider A | AC specialist |
| Provider B | Plumber |

## Preconditions

- Both approved, online and within radius.

## Steps

1. Publish AC Repair request.
2. Check notifications on both provider accounts.
3. Open nearby requests on each.
4. Compare the request identifier in each provider's nearby-request list.

## Expected Result

- Only matching AC provider receives the request.
- Plumber is excluded.
- The AC specialist receives the AC request; the plumbing account does not receive that request.
