---
tc_id: TC-AUTH-003
title: Verify Expired OTP Edge Case Handling During Customer Registration
priority: High
status:
  - completed
type: Functional
linked_requirement: Projects/Project-Fixly/Requirements/User-Flows/Auth/Customer-Registration.md
tags:
  - test-case
run_result: pass
---

# Test Data
| Field | Value |
| ----- | ----- |
| Mobile Number | +966501234567 |
| OTP Code | 9999 (Expired OTP timestamp) |
| Edge Case Code | EC-001 (OTP expired) |

# Preconditions
1. User has selected «أبغى خدمة» on APP-003 and entered mobile number `+966501234567` on APP-004.
2. User is on screen APP-005 / CUS-004.
3. The issued OTP code has exceeded its server-configured validity duration (EC-001).

# Steps
1. On screen APP-005 / CUS-004, input the expired OTP `9999`.
2. Submit the OTP code.
3. Observe server response, user interface feedback, and retry availability.

# Expected Result
1. Server rejects the OTP submission due to expiration (EC-001).
2. Application prevents navigation to CUS-005 Complete Profile.
3. *(Ambiguity / Gap)*: The source requirement identifies the expired-OTP edge case but does not specify the exact system response or recovery behavior (marked 'Clarification required'). Expected behavior should present an expiration error and enable requesting a fresh OTP.

# Notes
- Validates Error Flow E1 (EC-001) in UF-001.
- Status marked Draft pending clarification on the exact error text, retry countdown, and resend limits.

# Attachments

# Script

---
*Last Updated: 2026-11-29 13:55*
