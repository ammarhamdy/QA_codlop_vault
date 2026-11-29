---
tc_id: TC-SR-067
title: Verify admin chat permissions
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-023
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Admin A | No chat permission |
| Admin B | Authorized |

## Preconditions

- Request chat contains test messages.

## Steps

1. Attempt opening chat as A.
2. Repeat as B.
3. Inspect audit log.
4. Inspect the audit log after the authorized access attempt.

## Expected Result

- A denied access.
- B can view chat.
- Authorized access recorded in audit log.
- Unauthorized admin access is denied; authorized access is recorded.
