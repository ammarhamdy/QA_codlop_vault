---
tc_id: TC-SR-107
title: Verify customer confirms completion
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-041
tags:
- test-case
- regression
- positive
- smoke
---

## Test Data

| Field | Value |
|---|---|
| Decision | Confirm completion |

## Preconditions

- Order COMPLETION_REQUESTED.
- No dispute.

## Steps

1. Open the test order or relevant configuration and verify the baseline: decision = Confirm completion.
2. Open completion card.
3. Tap confirmation action.
4. Refresh request and rating screen.
5. Compare the resulting order status and completion or dispute record with the initial test data and the expected outcome below.

## Expected Result

- Status COMPLETED.
- Rating available.
- Financial release follows applicable guarantee rules.
