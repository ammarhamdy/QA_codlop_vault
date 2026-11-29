---
tc_id: TC-AUTH-002
title: Verify Onboarding Bypass for Non-First-Time User Navigating to Registration
priority: Medium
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
| App Launch State | Subsequent launch (onboarding already viewed) |
| Session State | Unauthenticated (no session token) |
| Target Screen | APP-003 «كيف تبغى تستخدم Fixly؟» |

# Preconditions
1. Fixly application has been launched previously on the device (onboarding viewed flag = true).
2. User is currently unauthenticated with no active session token stored.

# Steps
1. Launch the Fixly application without an authenticated session.
2. Observe the screen transition immediately following APP-001 Splash.
3. Verify whether APP-002 Onboarding is displayed.
4. Verify the display of APP-003 Choose Path.

# Expected Result
1. APP-002 Onboarding is bypassed and NOT displayed, in accordance with the first-time-only specification.
2. Application transitions directly to APP-003 «كيف تبغى تستخدم Fixly؟», presenting registration and login options.

# Notes
- Validates Alternative Flow A1 of UF-001.

# Attachments

# Script

---
*Last Updated: 2026-11-29 13:55*
