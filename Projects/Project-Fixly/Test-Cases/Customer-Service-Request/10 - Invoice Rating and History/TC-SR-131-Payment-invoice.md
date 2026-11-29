---
tc_id: TC-SR-131
title: Verify payment invoice
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §16
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Paid transaction | 230 SAR |
| Order | AC Repair |

## Preconditions

- Verified payment.
- Invoice generated.

## Steps

1. Open the test order or relevant configuration and verify the baseline: paid transaction = 230 SAR, order = AC Repair.
2. Open request invoice.
3. Compare invoice number, parties, service, amounts, reference and date with transaction.
4. Compare the resulting order details and invoice or rating record with the initial test data and the expected outcome below.

## Expected Result

- Invoice identifies correct order and payment.
- Displayed amounts and status match records.
