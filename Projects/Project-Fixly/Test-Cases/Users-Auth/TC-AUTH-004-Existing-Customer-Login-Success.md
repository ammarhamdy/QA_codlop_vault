---
tc_id: TC-AUTH-004
title: Verify Successful Login for Existing Customer with Active Account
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
| Path Choice | «عندي حساب، سجّل دخول» |
| Registered Mobile | +966551234567 |
| OTP Code | 5678 (Valid active OTP) |
| Account Role | CUSTOMER |

# Preconditions
1. Customer account exists with registered mobile number `+966551234567`.
2. Account status is active and verified as role `CUSTOMER` on the server.
3. User is currently unauthenticated on the device.

# Steps
1. Launch Fixly and navigate to APP-003 Choose Path.
2. Tap on «عندي حساب، سجّل دخول» (I have an account, log in).
3. On screen APP-004 / CUS-003, enter registered mobile number `+966551234567` and submit.
4. On screen APP-005 / CUS-004, enter the valid OTP `5678`.
5. Observe server response and application routing.

# Expected Result
1. Selecting «عندي حساب، سجّل دخول» opens the mobile authentication screen (APP-004).
2. Entering registered mobile number proceeds to OTP verification (APP-005).
3. Entering valid OTP allows server to determine actual account role as `CUSTOMER`.
4. Application opens Customer Navigation directly (CUS-010 Customer Home), bypassing onboarding, profile setup, and address selection steps.

# Notes
- Validates Main Flow Steps 1–4 of UF-002.

# Attachments

# Script

---
*Last Updated: 2026-11-29 13:55*
