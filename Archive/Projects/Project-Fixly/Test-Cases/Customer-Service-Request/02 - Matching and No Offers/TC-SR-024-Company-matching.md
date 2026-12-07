---
tc_id: TC-SR-024
title: Verify company matching
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-050
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Company HQ | 20 km |
| Technician base | 2 km |
| Radius | 5 km |

## Preconditions

- Company approved.
- Technician ACTIVE, available and matching.

## Steps

1. Publish request near technician base.
2. Inspect company matching distance.
3. Check company receives request.
4. Compare the company's eligibility using the technician base and headquarters distances.

## Expected Result

- Distance is based on eligible technician, not headquarters.
- Company qualifies within radius.
- The 2 km eligible technician makes the company eligible despite the headquarters being 20 km away.
