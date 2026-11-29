---
id: UF-004
name: Returning Customer Session Bootstrap
actor: Customer
goal: Open Fixly and continue to the customer interface using an existing session
entry: APP-001 Splash — app launch/bootstrap
pre: An existing session is available
post_success: Server identifies the account as CUSTOMER and the app opens CUS-010 Customer Home
post_failure: Not specified in the source document
reqs: []
status: Draft
---

## Main Flow

| # | Actor Action | System Response | Ref |
|---|--------------|-----------------|-----|
| 1 | Launches Fixly | Runs launch/bootstrap checks, including version, maintenance, and session checks | APP-001 |
| 2 | — | Detects that a session exists and requests/reads the actual account type and provider state from the server | APP-001 |
| 3 | — | Identifies the account as CUSTOMER | APP-001 |
| 4 | — | Opens the customer interface at CUS-010 | CUS-010 |

## Alternatives & Errors

| ID | At Step | Condition | System Behavior | Resumes At |
|----|---------|-----------|-----------------|------------|
| A1 | 2 | No session exists | The app follows the no-session path to mobile login/registration. The selected customer path is described under APP-003. | UF-001 or UF-002 |
| A2 | 3 | Server returns an account type other than CUSTOMER | The app builds navigation and permissions according to the actual role and state returned by the server. The destination is outside this customer-only flow. | Outside this flow |
