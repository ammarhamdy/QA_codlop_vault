---
tc_id: TC-SR-062
title: Verify start chat
priority: Medium
status: Needs clarification
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §10
tags:
- test-case
- regression
- positive
- proposed
- needs-clarification
---

## Test Data

| Field | Value |
|---|---|
| Offer | 200 SAR |
| Chat policy | After offer (proposed) |

## Preconditions

- Customer received offer.
- Provider available.

## Steps

1. Open offer.
2. Tap Chat.
3. Send a test message.
4. Check provider conversation.
5. Verify the chat is associated with the selected request and provider.

## Expected Result

- Under proposed policy chat opens for correct request.
- Final start timing requires approval.
- Chat availability after an offer follows the adopted policy; final opening point remains a business decision.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
