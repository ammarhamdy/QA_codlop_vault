---
tc_id: TC-SR-088
title: Verify all technicians reject
priority: High
status: Needs clarification
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §6.5
tags:
- test-case
- regression
- negative
- needs-clarification
---

## Test Data

| Field | Value |
|---|---|
| Technicians | T1,T2 |
| Decision | Both decline |

## Preconditions

- Paid company job.
- No other eligible technician.

## Steps

1. Open the test order or relevant configuration and verify the baseline: technicians = T1,T2, decision = Both decline.
2. Assign to T1 and decline.
3. Reassign to T2 and decline.
4. Inspect customer and owner views and payment.
5. Compare the resulting assigned provider and current job stage with the initial test data and the expected outcome below.

## Expected Result

- Pending: confirm final reassignment, cancellation and refund policy when all decline.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
