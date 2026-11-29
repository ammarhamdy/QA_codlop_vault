---
tc_id: TC-SR-144
title: Verify complaint within basic guarantee
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-063
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Basic | 20 SAR |
| Hold | 24 hours |
| Complaint | Hour 12 |

## Preconditions

- Completion requested.
- Guarantee held.

## Steps

1. Open the test order or relevant configuration and verify the baseline: basic = 20 SAR, hold = 24 hours, complaint = Hour 12.
2. Open complaint at hour 12.
3. Inspect guarantee timer and ledger.
4. Advance beyond original deadline.
5. Compare the resulting warranty or guarantee record and relevant financial entries with the initial test data and the expected outcome below.

## Expected Result

- Guarantee amount and timer frozen until decision.
- No normal release while complaint unresolved.
