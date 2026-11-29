---
tc_id: TC-SR-059
title: Verify concurrent offer acceptance
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-009; EC-014
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Offer A | 200 SAR |
| Offer B | 250 SAR |
| Devices | 2 |

## Preconditions

- Same customer logged in on two devices.
- Both offers active.

## Steps

1. Open A on device one and B on device two.
2. Submit acceptance simultaneously.
3. Inspect request and both offers.
4. Inspect the request and both offers after both attempts finish.

## Expected Result

- Only one offer accepted.
- Other offer cannot be accepted.
- No duplicate checkout agreement.
- Exactly one offer is accepted; the other cannot create a second payable agreement.
