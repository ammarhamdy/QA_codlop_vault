---
tc_id: TC-SR-051
title: Verify duplicate offer
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — BR-008
tags:
- test-case
- regression
- negative
---

## Test Data

| Field | Value |
|---|---|
| Provider | Provider A |
| First offer | 200 SAR |
| Second | 220 SAR |

## Preconditions

- Provider already has active offer on same request.

## Steps

1. Open request again as same provider.
2. Attempt second active offer.
3. Inspect customer offer list.
4. Refresh the offer list on the customer account.

## Expected Result

- At most one active offer exists for provider and request.
- Any permitted revision is not a duplicate.
- At most one active offer exists for Provider A on this request; revision behavior depends on policy.
