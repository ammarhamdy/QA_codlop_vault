---
tc_id: TC-SR-021
title: Verify provider outside radius
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §7
tags:
- test-case
- regression
- negative
---

## Test Data

| Field | Value |
|---|---|
| Wave radius | 5 km |
| Provider A | 6 km |
| Provider B | 2 km |

## Preconditions

- Both approved, online and matching.
- First wave configured.

## Steps

1. Publish request.
2. Inspect first-wave recipients before expansion.
3. Compare distances.
4. Check the recipients before the second wave starts.

## Expected Result

- A is excluded from first wave.
- B is eligible for first wave.
- The 6 km provider is excluded from the 5 km wave; the 2 km provider qualifies.
