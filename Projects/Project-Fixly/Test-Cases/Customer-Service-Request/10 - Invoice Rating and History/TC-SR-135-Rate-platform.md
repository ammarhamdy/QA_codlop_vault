---
tc_id: TC-SR-135
title: Verify rate platform
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §15
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Provider rating | 4 |
| Platform rating | 3 |

## Preconditions

- Completed order.
- Both rating actions available.

## Steps

1. Open the test order or relevant configuration and verify the baseline: provider rating = 4, platform rating = 3.
2. Submit provider rating.
3. Open platform rating.
4. Submit 3 stars.
5. Inspect stored ratings.
6. Compare the resulting order details and invoice or rating record with the initial test data and the expected outcome below.

## Expected Result

- Platform rating stored separately.
- Provider rating remains unchanged.
