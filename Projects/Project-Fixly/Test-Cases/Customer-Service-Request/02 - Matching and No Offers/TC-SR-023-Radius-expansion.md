---
tc_id: TC-SR-023
title: Verify radius expansion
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
| Wave 1 | 5 km |
| Wave 2 | 10 km |
| Delay | Configured value |
| Provider | 8 km |

## Preconditions

- Expansion enabled.
- No offers during first wave.

## Steps

1. Publish request.
2. Check first-wave recipients.
3. Wait configured expansion delay.
4. Check next-wave recipients.
5. Record the time and radius of each distribution wave.

## Expected Result

- Radius expands according to configuration.
- 8 km provider becomes eligible in second wave.
- The 8 km provider is not included in the 5 km wave and qualifies after expansion to 10 km.
