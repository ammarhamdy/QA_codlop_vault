---
tc_id: TC-SR-020
title: Verify suspended provider
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-007
tags:
- test-case
- regression
- negative
---

## Test Data

| Field | Value |
|---|---|
| Provider A | Suspended |
| Provider B | Active |

## Preconditions

- Both matching and within radius.

## Steps

1. Suspend A in admin.
2. Publish matching request.
3. Inspect both provider accounts.
4. Confirm the suspension is saved before publishing the request.

## Expected Result

- Suspended provider is excluded.
- Active eligible control can receive request.
- The suspended account is excluded despite its matching specialty and location.
