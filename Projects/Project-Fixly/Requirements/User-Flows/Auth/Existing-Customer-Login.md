---
id: UF-002
name: Existing Customer Login
actor: Customer
goal: Authenticate with a registered mobile number and access the customer interface
entry: APP-003 Choose Path — user selects «عندي حساب، سجّل دخول»
pre: Customer already has an account
post_success: Server identifies the account as CUSTOMER and the app opens Customer Navigation
post_failure: Not specified in the source document
reqs: []
status: Draft
---

## Main Flow

| # | Actor Action | System Response | Ref |
|---|--------------|-----------------|-----|
| 1 | Selects «عندي حساب، سجّل دخول» | Opens the mobile-number authentication step | APP-003 |
| 2 | Enters the registered mobile number | Proceeds to OTP verification | APP-004, CUS-003 |
| 3 | Enters the OTP | Server determines the actual account role and state | APP-005, CUS-004, CUS-004 |
| 4 | — | For a CUSTOMER account, opens Customer Navigation | CUS-010 |

## Alternatives & Errors

| ID | At Step | Condition | System Behavior | Resumes At |
|----|---------|-----------|-----------------|------------|
| E1 | 3 | OTP is expired (EC-001) | The source identifies the expired-OTP edge case but does not specify the system response or recovery behavior. Clarification required. | Not specified |
| A1 | 3 | The account role returned by the server is not CUSTOMER | The source states that the server opens the interface according to the account type. The non-customer destination is outside this customer-only flow. | Outside this flow |
| E2 | 2–3 | Mobile number is not registered as a customer | The source does not specify the system response. Clarification required. | Not specified |
