---
tc_id: TC-SR-019
title: Verify offline provider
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
| Provider A | Offline |
| Provider B | Online |

## Preconditions

- Both approved and matching within radius.

## Steps

1. Set A offline and B online.
2. Publish matching request.
3. Check notifications and nearby requests.
4. Check the two accounts before changing either availability setting again.

## Expected Result

- Offline provider receives no new request.
- Online eligible control can receive it.
- The offline account is excluded from new distribution, independently of its matching specialty.
