# UF-22: View Request History

**Actor:** Customer  
**Goal:** Review current and past requests  
**Entry Point:** My Requests  
**Preconditions:** Authenticated customer  
**Postconditions:** Order details accessible

## Main Flow

| # | User Action | System Response |
| --- | --- | --- |
| 1 | Open My Requests | Display customer requests |
| 2 | Select request | Display details and current status |
| 3 | Open pending completion | Display countdown and confirmation/problem actions |
| 4 | Open completed request | Display completion information and applicable invoice, rating or warranty options |

## Alternative / Error Flows

| ID | At Step | Condition | Result |
| --- | --- | --- | --- |
| A1 | 4 | Automatically completed | Show automatic completion badge |

## Diagram
```mermaid
flowchart TD
    S([Start]) --> N1["Open My Requests"]
    N1 --> R1["Display customer requests"]
    R1 --> N2["Select request"]
    N2 --> R2["Display details and current status"]
    R2 --> N3["Open pending completion"]
    N3 --> R3["Display countdown and confirmation/problem actions"]
    R3 --> N4["Open completed request"]
    N4 --> R4["Display completion information and applicable invoice, rating or warranty options"]
    R4 --> Z([End])
    N4 -.-> A1["Automatically completed: Show automatic completion badge"]
```

## Notes

- Related requirements: CUS-070/071; Section 14 and 17B.
