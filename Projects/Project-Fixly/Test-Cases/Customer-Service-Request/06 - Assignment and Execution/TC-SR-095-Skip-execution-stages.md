---
tc_id: TC-SR-095
title: Verify skip execution stages
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-011; §12
tags:
- test-case
- regression
- negative
- proposed
- proposed-test
---

## Test Data

| Field | Value |
|---|---|
| Order status | AWAITING_PAYMENT |

## Preconditions

- Unpaid accepted offer.
- Provider logged in.

## Steps

1. Open the test order or relevant configuration and verify the baseline: order status = AWAITING_PAYMENT.
2. Open provider job details.
3. Attempt Start Work via available UI or authorized test API.
4. Inspect order state.
5. Compare the resulting assigned provider and current job stage with the initial test data and the expected outcome below.

## Expected Result

- Proposed consistency check: unconfirmed job cannot enter execution.
