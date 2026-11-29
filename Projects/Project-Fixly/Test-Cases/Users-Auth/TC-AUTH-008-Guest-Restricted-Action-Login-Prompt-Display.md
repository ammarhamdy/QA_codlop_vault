---
tc_id: TC-AUTH-008
title: Verify Login Required Prompt Triggers When Guest Performs Restricted Action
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
| User State | Guest (Browsing via APP-006) |
| Selected Service | Plumbing - Leak Repair |
| Restricted Action | Tap «طلب الخدمة» (Request Service) |

# Preconditions
1. User is browsing Fixly as a Guest without an authenticated session (APP-006).
2. User is viewing a service details screen.

# Steps
1. Navigate through service categories as a guest on APP-006.
2. Open service details for «Plumbing - Leak Repair».
3. Tap the primary action button that requires an authenticated account («طلب الخدمة»).
4. Observe system response and modal/dialog behavior.

# Expected Result
1. Application intercepts the protected action.
2. System displays the APP-007 «سجّل دخولك» (Login Required) prompt dialog.
3. The originating service context and state are preserved.

# Notes
- Validates Steps 1–2 of UF-003.

# Attachments

# Script

---
*Last Updated: 2026-11-29 13:55*
