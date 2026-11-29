---
tc_id: TC-AUTH-009
title: Verify Successful Guest Authentication Returns User to Originating Action Context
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
| Origin Screen | Service Details: AC Maintenance |
| Registered Mobile | +966551112233 |
| OTP Code | 1234 (Valid OTP) |
| Account Role | CUSTOMER |

# Preconditions
1. User is browsing as a guest and attempted a restricted action on «Service Details: AC Maintenance».
2. APP-007 «سجّل دخولك» prompt is currently displayed.
3. Mobile `+966551112233` is registered as a customer.

# Steps
1. On the APP-007 prompt, select the sign-in option.
2. On screen APP-004 / CUS-003, enter registered mobile `+966551112233` and submit.
3. On screen APP-005 / CUS-004, enter valid OTP `1234`.
4. Observe server authentication response and post-login routing.

# Expected Result
1. Server authenticates user and confirms account role as `CUSTOMER`.
2. Customer Navigation is activated.
3. Application automatically returns the user to the exact originating action context («Service Details: AC Maintenance») rather than resetting to customer home.

# Notes
- Validates Main Flow Steps 3–5 of UF-003.

# Attachments

# Script

---
*Last Updated: 2026-11-29 13:55*
