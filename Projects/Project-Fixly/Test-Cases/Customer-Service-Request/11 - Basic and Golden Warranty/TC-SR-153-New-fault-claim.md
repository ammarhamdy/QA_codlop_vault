---
tc_id: TC-SR-153
title: Verify new fault claim
priority: High
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — EC-043
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Original fault | AC cooling |
| New fault | Unrelated plumbing |

## Preconditions

- Golden warranty active.
- Completed order.

## Steps

1. Open the test order or relevant configuration and verify the baseline: original fault = AC cooling, new fault = Unrelated plumbing.
2. Submit unrelated fault claim.
3. Review evidence as admin.
4. Reject with written reason.
5. Compare the resulting warranty or guarantee record and relevant financial entries with the initial test data and the expected outcome below.

## Expected Result

- Claim rejected with reason.
- No warranty payout for unrelated fault.
