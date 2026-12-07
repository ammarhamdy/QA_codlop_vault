---
tc_id: TC-AUTH-007
title: Verify System Handling When Entering Unregistered Mobile on Login Path
priority: Medium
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
| Mobile Number | +966540000000 (Unregistered) |

# Preconditions
1. Mobile number `+966540000000` is completely unregistered in the Fixly platform.
2. User has navigated to APP-003.

# Steps
1. Select «عندي حساب، سجّل دخول» on screen APP-003.
2. Enter unregistered mobile number `+966540000000` on screen APP-004.
3. Submit the mobile number.
4. Observe validation, server response, and error messaging.

# Expected Result
1. System recognizes that the mobile number is not registered as a customer.
2. User is prevented from logging in into an existing customer session.
3. *(Ambiguity / Gap)*: UF-002 states 'Mobile number is not registered as a customer: The source does not specify the system response. Clarification required.' Expected behavior (e.g. inline error message vs redirect to registration path) requires product team definition.

# Notes
- Validates Error Flow E2 in UF-002.
- Status marked Draft pending clarification on the unregistered mobile error response.

# Attachments

# Script

---
*Last Updated: 2026-11-29 13:55*
