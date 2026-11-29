---
tc_id: TC-SR-005
title: Verify review request
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — CUS-026
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Title | Leaking tap |
| Service | Plumbing |
| Type | ASAP |
| Address | Saved home address |

## Preconditions

- Customer is registered and logged in.
- The customer has opened the service request creation form.

## Steps

1. Open the Plumbing request form and enter Leaking tap as the title with a valid description.
2. Select ASAP and the saved home address.
3. Proceed to the review screen and compare the service, problem, timing and address with the form.
4. Return to the form without submitting.

## Expected Result

- The review displays the selected service and entered request data accurately.
- No request is published before the customer submits it.
