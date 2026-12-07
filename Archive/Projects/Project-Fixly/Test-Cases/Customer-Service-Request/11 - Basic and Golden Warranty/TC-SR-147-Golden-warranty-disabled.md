---
tc_id: TC-SR-147
title: Verify golden warranty disabled
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-064
tags:
- test-case
- regression
- negative
---

## Test Data

| Field | Value |
|---|---|
| Category | AC |
| Golden warranty | Disabled |

## Preconditions

- Admin can configure warranty.
- Accepted AC offer.

## Steps

1. Open the test order or relevant configuration and verify the baseline: category = AC, golden warranty = Disabled.
2. Disable golden warranty for AC.
3. Open checkout as customer.
4. Inspect warranty option.
5. Compare the resulting warranty or guarantee record and relevant financial entries with the initial test data and the expected outcome below.

## Expected Result

- Golden warranty purchase unavailable for category.
- Basic guarantee remains applicable.
