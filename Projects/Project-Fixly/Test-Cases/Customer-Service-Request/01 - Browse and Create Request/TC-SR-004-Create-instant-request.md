---
tc_id: TC-SR-004
title: Verify create instant request
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §8; BR-039
tags:
- test-case
- regression
- positive
- smoke
---

## Test Data

| Field | Value |
|---|---|
| Service | AC Repair |
| Title | AC not cooling |
| Description | Warm air from indoor unit |
| Materials | Yes |
| Type | ASAP |
| Address | Riyadh, Al Yasmin |

## Preconditions

- Customer is registered and logged in.
- The selected service is active.
- No offers submitted during test.

## Steps

1. Open AC Repair from the customer catalog.
2. Enter the problem title, description and materials preference from Test Data.
3. Choose ASAP, select the address and confirm the service map pin.
4. Review the entered information and submit the request.
5. Open tracking and locate the same request in My Requests.

## Expected Result

- Exactly one request is created with status PENDING while no offer is received.
- The saved service, problem, materials and location match the submitted data.
- Tracking shows the matching radar, notified-provider count and remaining time.
