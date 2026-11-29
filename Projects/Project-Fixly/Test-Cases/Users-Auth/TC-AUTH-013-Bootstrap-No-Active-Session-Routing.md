---
tc_id: TC-AUTH-013
title: Verify Bootstrap Routes to Unauthenticated Flow When No Session Exists
priority: High
status:
type: Functional
linked_requirement: Projects/Project-Fixly/Requirements/User-Flows/Auth/Returning-Customer-Session-Bootstrap.md
tags:
  - test-case
---

# Test Data
| Field | Value |
| ----- | ----- |
| Session State | Null / No session token stored in local storage |
| Target Initial Screen | APP-002 Onboarding or APP-003 Choose Path |

# Preconditions
1. Device has no active session token stored (e.g. fresh installation or user previously logged out).

# Steps
1. Launch the Fixly application.
2. Observe APP-001 Splash launch checks.
3. Observe screen navigation when session check returns false.

# Expected Result
1. Bootstrap check determines no session exists.
2. App does NOT open CUS-010 Customer Home.
3. App directs to unauthenticated flow (APP-002 Onboarding for first launch, or APP-003 Choose Path for registration/login).

# Notes
- Validates Alternative Flow A1 of UF-004.

# Attachments

# Script

---
*Last Updated: 2026-11-29 13:55*
