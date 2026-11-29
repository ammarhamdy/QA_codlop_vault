---
tc_id: TC-SR-030
title: Verify edit request without offers
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — §8
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Original title | AC not cooling |
| Updated title | AC leaking |

## Preconditions

- Customer owns NO_OFFERS request.

## Steps

1. Open request.
2. Select Edit.
3. Change problem title.
4. Review updated form.
5. Compare the revised title with the original on the review screen.

## Expected Result

- Editing path is available.
- Updated data appears in review.
- The review shows AC leaking rather than AC not cooling; post-edit redistribution is not assumed.
