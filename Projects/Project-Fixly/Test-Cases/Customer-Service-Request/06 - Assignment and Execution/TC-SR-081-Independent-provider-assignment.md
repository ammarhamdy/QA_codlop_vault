---
tc_id: TC-SR-081
title: Verify independent provider assignment
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §11
tags:
- test-case
- regression
- positive
- smoke
---

## Test Data

| Field | Value |
|---|---|
| Provider | Independent A |
| Offer | 200 SAR |

## Preconditions

- Customer accepted A offer.
- Sandbox ready.

## Steps

1. Open the test order or relevant configuration and verify the baseline: provider = Independent A, offer = 200 SAR.
2. Pay and wait for verification.
3. Open customer tracking.
4. Open A job list.
5. Compare the resulting assigned provider and current job stage with the initial test data and the expected outcome below.

## Expected Result

- Confirmed job belongs to selected independent provider.
- No company technician assignment required.
