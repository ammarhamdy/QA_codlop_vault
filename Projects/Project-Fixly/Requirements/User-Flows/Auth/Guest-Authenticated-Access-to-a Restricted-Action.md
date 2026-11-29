---
id: UF-003
name: Guest Authenticated Access to a Restricted Action
actor: Guest
goal: Authenticate as a customer and return to the action that required authentication
entry: APP-006 Guest Browse — guest selects an action that requires an account
pre: User is browsing Fixly as a guest and selects an action that requires authentication
post_success: User is authenticated and returned to the same place in the app
post_failure: Not specified in the source document
reqs: []
status: Draft
---

## Main Flow

| # | Actor Action | System Response | Ref |
|---|--------------|-----------------|-----|
| 1 | Browses Fixly as a guest | Displays the app without requiring an account | APP-006 |
| 2 | Selects an action that requires an account | Opens the «سجّل دخولك» prompt | APP-007 |
| 3 | Chooses to sign in and enters a mobile number | Proceeds to OTP verification | APP-004, CUS-003 |
| 4 | Enters the OTP | Server determines the actual account role and state | APP-005, CUS-004, CUS-004 |
| 5 | — | For a CUSTOMER account, opens Customer Navigation and returns the user to the same place from which authentication was requested | APP-007, CUS-010 |

## Alternatives & Errors

| ID | At Step | Condition | System Behavior | Resumes At |
|----|---------|-----------|-----------------|------------|
| E1 | 4 | OTP is expired (EC-001) | The source identifies the expired-OTP edge case but does not specify the system response or recovery behavior. Clarification required. | Not specified |
| A1 | 4 | Server identifies an account type other than CUSTOMER | The source states that the interface is selected according to the account type. The resulting non-customer route is outside this customer-only flow. | Outside this flow |
