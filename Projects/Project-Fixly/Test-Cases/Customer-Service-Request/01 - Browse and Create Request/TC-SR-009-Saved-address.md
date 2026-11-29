---
tc_id: TC-SR-009
title: Verify saved address
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §7–8
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Saved address | Home, Al Yasmin |
| Pin | Valid service location |

## Preconditions

- Customer has saved address.
- The customer has opened the service request creation form.

## Steps

1. Open the service address selector in the request form.
2. Select the saved Home address in Al Yasmin.
3. Confirm the map pin for that service location.
4. Review the address, submit and reopen request details.

## Expected Result

- The selected Home address and confirmed map pin are saved with the request.
- The request does not use a different saved address or the device location instead.
