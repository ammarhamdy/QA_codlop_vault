---
id: UF-001
name: Customer Registration
actor: Guest
goal: Register as a customer and reach the customer home screen
entry: APP-003 Choose Path — user selects «أبغى خدمة»
pre: User has no authenticated session and chooses the customer registration path
post_success: Customer completes the profile and address steps and reaches CUS-010 Customer Home
post_failure: Not specified in the source document
reqs: []
status: Draft
---

## Main Flow

| # | Actor Action | System Response | Ref |
|---|--------------|-----------------|-----|
| 1 | Opens Fixly without an authenticated session | If this is the first use, shows APP-002 Onboarding (first time only), then shows APP-003 «كيف تبغى تستخدم Fixly؟» | APP-001, APP-002, APP-003 |
| 2 | Selects «أبغى خدمة» | Starts the customer registration path | APP-003 |
| 3 | Enters a mobile number in the mobile-number screen | Proceeds to OTP | APP-004, CUS-003 |
| 4 | Enters the OTP | Proceeds to customer profile completion | APP-005, CUS-004 |
| 5 | Completes the customer profile | Proceeds to location permission | CUS-005 |
| 6 | Responds to the location permission step | Proceeds to add/confirm an address on the map | CUS-006 |
| 7 | Adds/confirms an address on the map | Proceeds to the customer home screen | CUS-007 |
| 8 | — | Displays the customer home screen | CUS-010 |

## Alternatives & Errors

| ID | At Step | Condition | System Behavior | Resumes At |
|----|---------|-----------|-----------------|------------|
| E1 | 4 | OTP is expired (EC-001) | The source identifies the expired-OTP edge case but does not specify the system response or recovery behavior. Clarification required. | Not specified |
| A1 | 1 | User is not a first-time user | APP-002 Onboarding is specified as first-time only. The subsequent behavior is not specified for this registration flow. | Not specified |
