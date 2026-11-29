---
tc_id: TC-AUTH-005
title: Verify Expired OTP Edge Case Handling During Existing Customer Login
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
| Registered Mobile | +966551234567 |
| OTP Code | 8888 (Expired OTP) |
| Edge Case Code | EC-001 (OTP expired) |

# Preconditions
1. Customer account exists with mobile `+966551234567`.
2. User selected «عندي حساب، سجّل دخول» and entered mobile on APP-004.
3. User is on screen APP-005 / CUS-004.
4. The generated OTP has expired on the backend server (EC-001).

# Steps
1. Enter expired OTP code `8888` on screen APP-005 / CUS-004.
2. Tap submit / verify.
3. Observe interface response and session status.

# Expected Result
1. Server identifies OTP expiration and rejects authentication.
2. Customer session is NOT established; user remains blocked from accessing CUS-010.
3. *(Ambiguity / Gap)*: The source notes EC-001 applies but specifies no explicit recovery mechanism or error message (marked 'Clarification required').

# Notes
- Validates Error Flow E1 (EC-001) in UF-002.
- Status marked Draft pending product clarification on expired OTP retry behavior.

# Attachments

# Script

---
*Last Updated: 2026-11-29 13:55*
