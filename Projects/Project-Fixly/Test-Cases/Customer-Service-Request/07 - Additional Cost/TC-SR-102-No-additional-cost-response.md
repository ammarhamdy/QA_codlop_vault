---
tc_id: TC-SR-102
title: Verify no additional cost response
priority: High
status: Needs clarification
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §13
tags:
- test-case
- regression
- positive
- needs-clarification
---

## Test Data

| Field | Value |
|---|---|
| Extra | 100 SAR |
| Customer response | None |

## Preconditions

- Additional cost pending.
- Job IN_PROGRESS.

## Steps

1. Open the test order or relevant configuration and verify the baseline: extra = 100 SAR, customer response = None.
2. Submit extra as provider.
3. Leave unanswered.
4. Observe request after configured or proposed deadline.
5. Compare the resulting original order total and additional-cost status with the initial test data and the expected outcome below.

## Expected Result

- Pending: confirm response deadline and effect on work and order state.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
