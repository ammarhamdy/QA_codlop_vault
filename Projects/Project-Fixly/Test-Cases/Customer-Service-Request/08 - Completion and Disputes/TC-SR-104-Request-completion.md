---
tc_id: TC-SR-104
title: Verify request completion
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §14; BR-041
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Completion note | AC cooling restored |
| Photo | repair.jpg |

## Preconditions

- Job IN_PROGRESS.
- Work finished.

## Steps

1. Open the test order or relevant configuration and verify the baseline: completion note = AC cooling restored, photo = repair.jpg.
2. Open completion form.
3. Enter note and attach evidence.
4. Submit completion request.
5. Open customer notification.
6. Compare the resulting order status and completion or dispute record with the initial test data and the expected outcome below.

## Expected Result

- Status COMPLETION_REQUESTED.
- Customer notified.
- Confirmation window begins.
