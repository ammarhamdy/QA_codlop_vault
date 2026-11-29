---
tc_id: TC-SR-010
title: Verify location permission denied
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — EC-003; §33
tags:
- test-case
- regression
- negative
---

## Test Data

| Field | Value |
|---|---|
| Location permission | Denied |
| Address | Riyadh, Al Yasmin |

## Preconditions

- Customer is registered and logged in.
- Location permission not granted.

## Steps

1. Open the location selection step of a new request.
2. Deny the operating system location permission prompt.
3. Locate the manual address or map selection option.
4. Enter the Riyadh address and select the service location manually.

## Expected Result

- A manual location selection path remains available despite permission denial.
- The customer can continue entering the service location without granting device location access.
