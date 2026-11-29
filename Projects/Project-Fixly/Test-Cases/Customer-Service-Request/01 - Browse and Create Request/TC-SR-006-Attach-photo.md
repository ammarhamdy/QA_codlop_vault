---
tc_id: TC-SR-006
title: Verify attach photo
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §8
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| File | ac_problem.jpg (valid under configured limits) |

## Preconditions

- Customer is registered and logged in.
- The customer has opened the service request creation form.

## Steps

1. Open the attachments section of the AC Repair request form.
2. Select ac_problem.jpg and wait for upload completion.
3. Continue to review and inspect the attachment.
4. Submit the request and reopen its details.

## Expected Result

- The valid photo uploads successfully and appears in the review.
- The same photo is linked to the newly created request and is accessible in its details.
