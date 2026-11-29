---
tc_id: TC-SR-145
title: Verify basic guarantee expiry
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-062
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Basic | 20 SAR |
| Platform share | 25% |
| Hold | 24 hours |

## Preconditions

- Completion requested.
- No complaint.
- Configured split.

## Steps

1. Open the test order or relevant configuration and verify the baseline: basic = 20 SAR, platform share = 25%, hold = 24 hours.
2. Advance clock beyond hold.
3. Inspect guarantee ledger and balances.
4. Compare the resulting warranty or guarantee record and relevant financial entries with the initial test data and the expected outcome below.

## Expected Result

- 5 SAR allocated to platform.
- 15 SAR allocated to provider under section 17C.
