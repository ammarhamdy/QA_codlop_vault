---
tc_id: TC-SR-155
title: Verify free warranty visit
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-035
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Claim | Approved |
| Original provider | Accepts |

## Preconditions

- Valid same-fault claim.
- Original provider available.

## Steps

1. Open the test order or relevant configuration and verify the baseline: claim = Approved, original provider = Accepts.
2. Approve claim as admin.
3. Accept free visit as original provider.
4. Complete repair.
5. Inspect claim and payment records.
6. Compare the resulting warranty or guarantee record and relevant financial entries with the initial test data and the expected outcome below.

## Expected Result

- Repair performed without new customer payment or commission.
- Claim closed after resolution.
