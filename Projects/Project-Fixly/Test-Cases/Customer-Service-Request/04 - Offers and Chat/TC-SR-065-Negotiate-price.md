---
tc_id: TC-SR-065
title: Verify negotiate price
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-013
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Offer | 200 SAR |
| Chat agreement | 180 SAR |

## Preconditions

- Active offer and chat available.

## Steps

1. Discuss 180 SAR in chat.
2. Do not revise offer.
3. Open offer and checkout if accepted.
4. Open the official offer and checkout summary after the conversation.

## Expected Result

- Financial agreement remains 200 SAR.
- Chat alone does not change price.
- The negotiated chat text alone does not change the agreed financial amount.
