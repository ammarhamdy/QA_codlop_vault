---
tc_id: TC-SR-052
title: Verify below minimum price
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — AC-Setting-03
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Service | Plumbing |
| Minimum | 100 SAR |
| Offer | 90 SAR |

## Preconditions

- Admin configured minimum.
- Provider eligible.

## Steps

1. Open request as provider.
2. Enter 90 SAR and valid ETA.
3. Submit offer.
4. Inspect customer list.
5. Try a second offer at the configured minimum as a control.

## Expected Result

- Offer rejected with clear validation.
- No 90 SAR offer appears.
- 90 SAR is rejected; 100 SAR satisfies the minimum-price rule if other conditions are valid.
