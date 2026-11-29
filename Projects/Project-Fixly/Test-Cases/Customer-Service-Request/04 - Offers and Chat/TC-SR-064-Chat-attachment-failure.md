---
tc_id: TC-SR-064
title: Verify chat attachment failure
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — EC-031
tags:
- test-case
- regression
- negative
---

## Test Data

| Field | Value |
|---|---|
| Attachment | ac.jpg |
| Network | Disconnected |

## Preconditions

- Request chat open.
- Network initially available.

## Steps

1. Select attachment.
2. Disconnect during upload.
3. Inspect send status.
4. Reconnect.
5. Restore the connection and inspect the conversation again.

## Expected Result

- Failed attachment is not marked successfully sent.
- No phantom attachment appears to recipient.
- A failed attachment is not displayed as successfully delivered.
