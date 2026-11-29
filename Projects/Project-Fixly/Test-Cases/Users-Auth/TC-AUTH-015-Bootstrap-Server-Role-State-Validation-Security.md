---
tc_id: TC-AUTH-015
title: Verify Server Authoritative Role Validation Prevents Local State Tampering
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
| Tampered Client Cache | cached_role: CUSTOMER |
| Authoritative Server Role | role: PROVIDER, state: PENDING |
| Session Identifier | Valid token for User 4040 |

# Preconditions
1. Client local storage/cache is altered to claim `cached_role: CUSTOMER`.
2. Backend server database holds actual role `PROVIDER` with status `PENDING`.
3. A valid authentication token is present.

# Steps
1. Launch Fixly application with the tampered local cache.
2. Observe outgoing bootstrap request from APP-001 Splash.
3. Verify server response handling for account role and provider state.
4. Observe the resulting navigation screen.

# Expected Result
1. App does NOT rely solely on locally cached role to grant access to CUS-010 Customer Home.
2. App requests authoritative account type and state from server during bootstrap.
3. App receives `PROVIDER` + `PENDING` from server and renders Application Status screen, enforcing server-authoritative role control.

# Notes
- Validates technical security requirement: Interface and navigation construction must be governed strictly by server-returned role/state, preventing client-side role manipulation.

# Attachments

# Script

---
*Last Updated: 2026-11-29 13:55*
