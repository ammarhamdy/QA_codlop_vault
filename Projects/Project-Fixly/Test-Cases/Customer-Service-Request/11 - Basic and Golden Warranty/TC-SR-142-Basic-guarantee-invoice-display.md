---
tc_id: TC-SR-142
title: Verify basic guarantee invoice display
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-060
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Basic guarantee | 24 hours |

## Preconditions

- Paid order with mandatory basic guarantee.

## Steps

1. Open the test order or relevant configuration and verify the baseline: basic guarantee = 24 hours.
2. Open customer invoice.
3. Inspect guarantee information and total.
4. Compare the resulting warranty or guarantee record and relevant financial entries with the initial test data and the expected outcome below.

## Expected Result

- Basic guarantee shown as information only.
- No additional customer charge.
