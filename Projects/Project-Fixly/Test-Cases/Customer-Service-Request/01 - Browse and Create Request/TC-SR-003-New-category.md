---
tc_id: TC-SR-003
title: Verify new category
priority: Medium
status: Ready
type: Functional
linked_requirement: Fixly Master Analysis v3.5 — AC-Setting-14
tags:
- test-case
- regression
- positive
---

## Test Data

| Field | Value |
|---|---|
| Category | Tank Cleaning |

## Preconditions

- Admin can manage categories.
- Customer and provider logged in.

## Steps

1. Open Categories and Services as an authorized admin.
2. Create Tank Cleaning as an active category and save.
3. Refresh the customer Home catalog.
4. Open the provider specialty selection and locate the new category.

## Expected Result

- Tank Cleaning appears in the customer catalog and provider specialty list.
- The displayed category name matches the saved name.
