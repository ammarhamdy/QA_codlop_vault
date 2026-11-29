---
tc_id: TC-SR-018
title: Verify unapproved provider
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-001
tags:
- test-case
- regression
- negative
---

## Test Data

| Field | Value |
|---|---|
| Provider A | Unapproved |
| Provider B | Approved |

## Preconditions

- Both online and matching specialty within radius.

## Steps

1. Publish AC Repair request.
2. Check distribution records and both provider accounts.
3. Inspect the unapproved account before any approval change is made.

## Expected Result

- Unapproved provider receives no request.
- Approved eligible control can receive it.
- The request is not distributed to the unapproved account even though its specialty and location match.
