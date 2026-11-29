---
tc_id: TC-SR-002
title: Verify Disabled Service Cannot Be Requested
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-028
tags:
- test-case
- regression
- negative
---

## Test Data

| Field | Value |
|---|---|
| Category | Air Conditioning |
| Service | AC Repair |
| Control service | AC Cleaning |

## Preconditions

- Customer is registered and logged in.
- Admin can manage services.
- Both services active.
- A historical repair request exists.

## Steps

1. Sign in to the admin dashboard and open Categories and Services.
2. Disable AC Repair and save the change.
3. Refresh the customer catalog and open Air Conditioning.
4. Check whether AC Repair can be selected for a new request.
5. Open the historical AC Repair request from My Requests.

## Expected Result

- The disabled status is saved.
- AC Repair is unavailable for new requests, while AC Cleaning remains available.
- The historical request remains accessible with its original details.
