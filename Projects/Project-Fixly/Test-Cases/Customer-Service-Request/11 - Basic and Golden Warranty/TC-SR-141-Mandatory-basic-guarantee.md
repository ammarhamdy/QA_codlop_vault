---
tc_id: TC-SR-141
title: Verify mandatory basic guarantee
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-059–060
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Customer total | 230 SAR |
| Provider entitlement | 183.50 SAR |
| Basic | 20 SAR |
| Golden | None |

## Preconditions

- Fixed basic guarantee configured.
- Financial fixture matches section 17C.

## Steps

1. Open the test order or relevant configuration and verify the baseline: customer total = 230 SAR, provider entitlement = 183.50 SAR, basic = 20 SAR, golden = None.
2. Pay order without golden warranty.
3. Inspect customer invoice and provider ledger.
4. Compare the resulting warranty or guarantee record and relevant financial entries with the initial test data and the expected outcome below.

## Expected Result

- Customer pays 230 SAR.
- 20 SAR held from provider entitlement.
- No extra basic guarantee charge.
