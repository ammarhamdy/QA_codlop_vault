---
tc_id: TC-SR-029
title: Verify extend waiting
priority: Medium
status: Needs clarification
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §8
tags:
- test-case
- regression
- positive
- needs-clarification
---

## Test Data

| Field | Value |
|---|---|
| Request status | NO_OFFERS |

## Preconditions

- Customer owns request.
- Offer window ended without offers.

## Steps

1. Open NO_OFFERS details.
2. Select Extend.
3. Observe tracking and new deadline.
4. Record the deadline and recipient count before and after selecting Extend.

## Expected Result

- Extension action is available.
- Extension count and redistribution require clarification.
- Only availability of the Extend action is confirmed; redistribution and extension limits remain unresolved.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
