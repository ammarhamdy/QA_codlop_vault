---
tc_id: TC-AUTH-012
title: Verify Automatic Session Bootstrap and Direct Navigation to Customer Home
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
| Session Identifier | Active valid session token (JWT) |
| Customer ID | CUS-8801 |
| Server Account State | role: CUSTOMER, status: ACTIVE |

# Preconditions
1. Fixly app contains an existing, unexpired session token for Customer `CUS-8801`.
2. Customer account is active on the server.
3. Network connectivity is available.

# Steps
1. Launch the Fixly application.
2. Observe APP-001 Splash execution: version check, maintenance check, and session detection.
3. Observe bootstrap network communication with the backend.
4. Verify the destination screen after splash.

# Expected Result
1. App runs launch/bootstrap checks (version, maintenance, session) at APP-001.
2. Session existence is detected; app queries backend for authoritative account type.
3. Server identifies account as `CUSTOMER`.
4. Application opens CUS-010 Customer Home directly without prompting for login or onboarding.

# Notes
- Validates Main Flow Steps 1–4 of UF-004.

# Attachments

# Script

---
*Last Updated: 2026-11-29 13:55*
