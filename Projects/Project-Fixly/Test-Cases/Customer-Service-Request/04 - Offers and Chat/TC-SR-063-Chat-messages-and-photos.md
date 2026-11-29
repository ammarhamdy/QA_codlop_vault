---
tc_id: TC-SR-063
title: Verify chat messages and photos
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-012
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Message | Can you bring parts? |
| Photo | ac.jpg |

## Preconditions

- Request chat available.
- Both parties logged in.

## Steps

1. Send text and photo as customer.
2. Open conversation as provider.
3. Reply with text.
4. Reopen chat.
5. Open the same conversation on the receiving account.

## Expected Result

- Messages and photo associated with correct request.
- Both parties see correct conversation.
- The text and photo are associated with the correct request and visible to the intended participant.
