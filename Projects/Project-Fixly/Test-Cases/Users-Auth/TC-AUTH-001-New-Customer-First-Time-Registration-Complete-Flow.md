---
tc_id: TC-AUTH-001
title: Verify Complete Registration Flow for First-Time Customer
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
| App Launch State | First-time clean launch (no cache, no session) |
| Selected Path | «أبغى خدمة» (Request a service) |
| Mobile Number | +966501234567 |
| OTP Code | 1234 (Valid active code) |
| Customer Name | Ahmed Al-Harbi |
| Location Permission | Granted / Allow |
| Address Selection | King Fahd Road, Al Olaya, Riyadh (Pinned on Map) |

# Preconditions
1. Fixly application is installed with no active authenticated session and no prior launch history.
2. Mobile number `+966501234567` is not registered in the system.
3. Device location services and network connection are enabled.

# Steps
1. Launch the Fixly application for the first time.
2. Observe screen sequence: verify APP-002 Onboarding is presented, then proceed to APP-003 «كيف تبغى تستخدم Fixly؟».
3. Select the «أبغى خدمة» option on APP-003.
4. On screen APP-004 / CUS-003, enter mobile number `+966501234567` and tap submit.
5. On screen APP-005 / CUS-004, enter the received valid OTP `1234`.
6. On screen CUS-005 Complete Profile, enter name `Ahmed Al-Harbi` and submit.
7. On screen CUS-006 Location Permission, tap «Allow / Grant».
8. On screen CUS-007 Add Address Map, locate and confirm pin at `King Fahd Road, Al Olaya, Riyadh`.
9. Confirm the address and complete the registration sequence.

# Expected Result
1. APP-002 Onboarding is displayed on first launch, followed by APP-003 Choose Path.
2. Selecting «أبغى خدمة» initiates the customer registration path.
3. Entering mobile number proceeds to screen APP-005 / CUS-004 OTP verification.
4. Entering valid OTP verifies user and advances to CUS-005 Customer Profile completion.
5. Completing profile information transitions to CUS-006 Location Permission step.
6. Granting location permission transitions to CUS-007 Add Address Map.
7. Confirming address on the map completes registration and navigates directly to CUS-010 Customer Home screen.

# Notes
- Directly validates Main Flow Steps 1–8 of UF-001 (Customer Registration).

# Attachments

# Script

---
*Last Updated: 2026-11-29 13:55*
