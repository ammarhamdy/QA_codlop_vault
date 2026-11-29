---
tc_id: TC-AUTH-011
title: Verify Non-Customer Role Routing When Authenticating from Guest Restricted Action
priority: High
status:
type: Functional
linked_requirement: Projects/Project-Fixly/Requirements/User-Flows/Auth/Guest-Authenticated-Access-to-a Restricted-Action.md
tags:
  - test-case
---

# Test Data
| Field | Value |
| ----- | ----- |
| Mobile Number | +966581234567 |
| OTP Code | 1234 (Valid OTP) |
| Server-Returned Role | PROVIDER (Status: APPROVED) |

# Preconditions
1. Guest initiated sign-in via APP-007 from a restricted customer action.
2. Mobile number `+966581234567` belongs to an approved Provider account.

# Steps
1. Enter mobile number `+966581234567` on screen APP-004.
2. Enter valid OTP `1234` on screen APP-005.
3. Observe role determination and application routing.

# Expected Result
1. Server identifies account role as `PROVIDER`.
2. App routes user to the appropriate provider interface.
3. User is NOT returned to the customer restricted action or customer navigation.

# Notes
- Validates Alternative Flow A1 of UF-003.

# Attachments

# Script

---
*Last Updated: 2026-11-29 13:55*
