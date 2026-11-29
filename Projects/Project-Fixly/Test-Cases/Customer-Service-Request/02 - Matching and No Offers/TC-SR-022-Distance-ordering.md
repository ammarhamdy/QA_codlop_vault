---
tc_id: TC-SR-022
title: Verify distance ordering
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — AC-Setting-02
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Distances | 1,2,3,4,4.5,4.7,4.9 km |
| Batch | 5 |
| Radius | 5 km |

## Preconditions

- Seven approved online matching providers.

## Steps

1. Set first-wave radius and batch size.
2. Publish request.
3. Inspect first-wave recipients.
4. Compare the recipient IDs with the seven distances in Test Data.

## Expected Result

- Only five nearest eligible providers receive first-wave notification.
- The first five recipients are at 1, 2, 3, 4 and 4.5 km; the remaining two are not in the first batch.
