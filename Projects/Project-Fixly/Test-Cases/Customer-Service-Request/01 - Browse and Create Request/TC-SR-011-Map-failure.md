---
tc_id: TC-SR-011
title: Verify map failure
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — EC-004
tags:
- test-case
- regression
- negative
- proposed
- proposed-test
---

## Test Data

| Field | Value |
|---|---|
| Map response | Unavailable |

## Preconditions

- Request location screen open.
- Map failure can be simulated.

## Steps

1. Simulate an unavailable map response in the test environment.
2. Open the service location step and attempt to load the map.
3. Check the error state and attempt to confirm without a valid location.
4. Restore the map connection and reload the location step.

## Expected Result

- The map failure is communicated rather than presented as a valid location.
- No fabricated coordinates are saved (proposed resilience check).
