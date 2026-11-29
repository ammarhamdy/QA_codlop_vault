---
tc_id: TC-SR-007
title: Verify photo upload failure
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — EC-005
tags:
- test-case
- regression
- negative
---

## Test Data

| Field | Value |
|---|---|
| File | ac_problem.jpg |
| Network | Disconnected during upload |

## Preconditions

- The customer has opened the service request creation form.
- Network initially available.

## Steps

1. Select ac_problem.jpg in the request attachments section.
2. Interrupt the network while the upload is in progress.
3. Inspect the upload status and any error message.
4. Restore the connection and retry the upload if the retry action is available.

## Expected Result

- The failed upload is communicated to the customer.
- The incomplete photo is not treated as a successful attachment.
- A successful retry does not create duplicate attachments (resilience check).
