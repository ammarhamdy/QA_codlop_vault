---
tc_id: TC-SR-012
title: Verify required fields
priority: Medium
status: Needs clarification
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §8
tags:
- test-case
- regression
- positive
- needs-clarification
---

## Test Data

| Field | Value |
|---|---|
| Fields | Service, title, description, address, pin, materials, attachments |

## Preconditions

- Valid request baseline prepared.

## Steps

1. Prepare a complete valid AC Repair request.
2. Clear one field and attempt to proceed through review and submission.
3. Record the validation message and whether submission is permitted.
4. Restore the field and repeat independently for every listed field.

## Expected Result

- Blocked: the approved mandatory/optional field matrix is required before judging the results.
- Once approved, each mandatory field must prevent invalid submission and each optional field must permit omission.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
