---
tc_id: TC-SR-163
title: Verify fixed share exceeds guarantee
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-066
tags:
- test-case
- regression
- negative
---

## Test Data

| Field | Value |
|---|---|
| Golden amount | 25 SAR |
| Fixed provider share | 30 SAR |

## Preconditions

- Admin can configure golden distribution.

## Steps

1. Open the test order or relevant configuration and verify the baseline: golden amount = 25 SAR, fixed provider share = 30 SAR.
2. Select fixed provider share mode.
3. Enter 30 SAR against 25 SAR warranty.
4. Attempt save.
5. Compare the resulting warranty or guarantee record and relevant financial entries with the initial test data and the expected outcome below.

## Expected Result

- Configuration exceeding warranty amount rejected.
- No invalid distribution saved.
