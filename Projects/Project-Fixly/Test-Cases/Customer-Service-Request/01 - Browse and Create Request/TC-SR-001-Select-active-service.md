---
tc_id: TC-SR-001
title: Verify Active Service Can Be Selected
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §8; CUS-010–020
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Category | Air Conditioning |
| Service | AC Repair |
| Category Status | Active |
| Service Status | Active |

## Preconditions

- Customer is registered and logged in.
- Air Conditioning is active.
- AC Repair is an active service under Air Conditioning.

## Steps

1. Navigate to the customer Home screen.
2. Open Air Conditioning and locate AC Repair in the service list.
3. Select AC Repair and review its details.
4. Tap the service request action and inspect the creation form.

## Expected Result

- AC Repair appears under Air Conditioning.
- The details belong to AC Repair, not another service.
- The creation form opens for the selected service without errors.
