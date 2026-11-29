---
tc_id: TC-SR-047
title: Verify scheduled payment timing
priority: Medium
status: Needs clarification
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — SCH-10; DEC-042
tags:
- test-case
- regression
- positive
- proposed
- needs-clarification
---

## Test Data

| Field | Value |
|---|---|
| Scheduled offer | 220 SAR |
| Appointment | Tomorrow |

## Preconditions

- Valid offer available.
- Payment sandbox ready.

## Steps

1. Accept scheduled offer.
2. Observe checkout entry and payment deadline.
3. Check appointment confirmation before and after payment.
4. Record whether checkout opens immediately or payment is deferred.

## Expected Result

- Current proposed flow requires payment on acceptance.
- Final timing needs business approval.
- The payment timing must follow the approved scheduled-payment policy; the alternative remains open.

> Do not assign Pass/Fail to unresolved behavior until the relevant business decision is approved.
