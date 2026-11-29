---
tc_id: TC-SR-146
title: Verify complaint after basic guarantee before confirmation
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §17C
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Basic hold | 24 hours |
| Confirmation | 48 hours |
| Complaint | Hour 30 |

## Preconditions

- Completion requested.
- Customer has not confirmed.
- Basic hold elapsed.

## Steps

1. Open the test order or relevant configuration and verify the baseline: basic hold = 24 hours, confirmation = 48 hours, complaint = Hour 30.
2. Advance to hour 30.
3. Open dispute.
4. Inspect remaining pending earnings and admin case.
5. Compare the resulting warranty or guarantee record and relevant financial entries with the initial test data and the expected outcome below.

## Expected Result

- Complaint handled from pending entitlement per section 17C.
- Relevant funds subject to dispute decision.
