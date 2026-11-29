---
tc_id: TC-AUTH-010
title: Verify Expired OTP Edge Case Handling During Guest In-Flow Authentication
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
| Registered Mobile | +966551112233 |
| OTP Code | 7777 (Expired OTP) |
| Edge Case Code | EC-001 (OTP expired) |

# Preconditions
1. Guest triggered APP-007 prompt from a restricted action and entered mobile on APP-004.
2. User is on screen APP-005 / CUS-004.
3. Issued OTP has expired (EC-001).

# Steps
1. Enter expired OTP code `7777` on screen APP-005.
2. Submit the code.
3. Observe application behavior and return-flow state.

# Expected Result
1. Server rejects expired OTP (EC-001).
2. User remains unauthenticated; return to restricted action is NOT triggered.
3. *(Ambiguity / Gap)*: UF-003 identifies EC-001 but specifies no explicit recovery flow or error message ('Clarification required').

# Notes
- Validates Error Flow E1 (EC-001) in UF-003.
- Status marked Draft pending clarification.

# Attachments

# Script

---
*Last Updated: 2026-11-29 13:55*
