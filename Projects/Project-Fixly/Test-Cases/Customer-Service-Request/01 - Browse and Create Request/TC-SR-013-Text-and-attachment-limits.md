---
tc_id: TC-SR-013
title: Verify text and attachment limits
priority: Medium
status: Needs clarification
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §8; DEC files
tags:
- test-case
- regression
- positive
- needs-clarification
---

## Test Data

| Field | Value |
|---|---|
| Text lengths | L-1/L/L+1 |
| File size | S-1/S/S+1 |
| Count | N-1/N/N+1 |
| Types | JPG, PDF, unsupported sample |

## Preconditions

- Approved limits must be supplied.
- Request form available.

## Steps

1. Obtain the approved text length, file size, count and format limits.
2. Test each text field at L-1, L and L+1 using a fresh valid request.
3. Repeat for attachment size S and count N, changing only one variable at a time.
4. Try each approved and unsupported file type and record the result.

## Expected Result

- Blocked until the limits and permitted formats are approved.
- After approval, compare each boundary result with the corresponding rule
-  do not infer numeric limits from dispute attachments.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
