---
tc_id: TC-AUTH-014
title: Verify Bootstrap Routes to Non-Customer Interface Based on Server Account Role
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
| Session Identifier | Valid session token for Provider ID PRO-3301 |
| Server-Returned Role | PROVIDER (Status: APPROVED) |

# Preconditions
1. Device stores an active session token for an approved Provider account `PRO-3301`.

# Steps
1. Launch the Fixly application.
2. Observe APP-001 Splash bootstrap communication.
3. Observe interface construction and destination screen.

# Expected Result
1. App detects session and queries server for account type and state.
2. Server returns role `PROVIDER`.
3. App builds navigation and permissions according to the provider role and opens the Provider interface, NOT CUS-010 Customer Home.

# Notes
- Validates Alternative Flow A2 of UF-004.

# Attachments

# Script

---
*Last Updated: 2026-11-29 13:55*
