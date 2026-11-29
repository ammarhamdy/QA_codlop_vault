---
tc_id: TC-SR-055
title: Verify late offer submission
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — AC-Setting-01
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Offer window | 30 minutes |
| Attempt | Minute 31 |

## Preconditions

- Request published.
- Provider has not offered.

## Steps

1. Configure window.
2. Wait until minute 31.
3. Attempt to submit valid offer.
4. Check the offer list after the late submission attempt.

## Expected Result

- Server rejects late offer.
- No new active offer created.
- No new valid offer is created at minute 31 of the 30-minute window.
