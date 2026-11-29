---
tc_id: TC-AUTH-006
title: Verify Interface Dispatch When Logging In Account Has Non-Customer Role
priority: High
status:
type: Functional
linked_requirement: Projects/Project-Fixly/Requirements/User-Flows/Auth/Existing-Customer-Login.md
tags:
  - test-case
---

# Test Data
| Field | Value |
| ----- | ----- |
| Path Choice | «عندي حساب، سجّل دخول» |
| Mobile Number | +966591234567 |
| OTP Code | 4321 (Valid OTP) |
| Server-Returned Role | PROVIDER (Status: APPROVED) |

# Preconditions
1. Account registered with mobile `+966591234567` has role `PROVIDER` (not CUSTOMER).
2. User is unauthenticated on APP-003.

# Steps
1. Select «عندي حساب، سجّل دخول» on screen APP-003.
2. Enter mobile number `+966591234567` on APP-004.
3. Enter valid OTP `4321` on screen APP-005.
4. Observe server response and interface routing.

# Expected Result
1. Server authenticates credentials and returns account role `PROVIDER`.
2. App opens the interface corresponding to the provider account type and state.
3. User is NOT routed to Customer Navigation (CUS-010).

# Notes
- Validates Alternative Flow A1 of UF-002.
- Directly reinforces technical rule: Routing depends on server-returned role, not user entry selection.

# Attachments

# Script

---
*Last Updated: 2026-11-29 13:55*
