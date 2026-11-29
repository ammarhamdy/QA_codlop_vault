---
tc_id: TC-SR-014
title: Verify save draft
priority: Medium
status: Needs clarification
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §8 DRAFT
tags:
- test-case
- regression
- positive
- needs-clarification
---

## Test Data

| Field | Value |
|---|---|
| Draft title | AC not cooling |
| Description | Warm air |

## Preconditions

- Customer is registered and logged in.
- Unsubmitted form open.

## Steps

1. Open a new AC Repair request and enter the title and description.
2. Leave the creation flow without submitting.
3. Reopen the app and look for the unfinished request.
4. If a resume action exists, open it and compare the saved data.

## Expected Result

- Blocked: draft persistence, resume entry and discard behavior are not specified.
- Record whether data is retained without treating either outcome as a defect before approval.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
