# UF-14: Reject Additional Cost

**Actor:** Customer  
**Goal:** Reject unagreed additional work  
**Entry Point:** Additional cost request  
**Preconditions:** Pending customer decision  
**Postconditions:** Original scope remains

## Main Flow

| # | User Action | System Response |
| --- | --- | --- |
| 1 | Review request | Display reason and amount |
| 2 | Reject | Record rejection and notify provider |
| 3 | Continue original scope if possible | Keep original financial agreement |

## Alternative / Error Flows

| ID | At Step | Condition | Result |
| --- | --- | --- | --- |
| A1 | 3 | Original work cannot continue | Escalate or cancel according to policy; financial outcome open |

## Diagram
```mermaid
flowchart TD
    S([Start]) --> N1["Review request"]
    N1 --> R1["Display reason and amount"]
    R1 --> N2["Reject"]
    N2 --> R2["Record rejection and notify provider"]
    R2 --> N3["Continue original scope if possible"]
    N3 --> R3["Keep original financial agreement"]
    R3 --> Z([End])
    N3 -.-> A1["Original work cannot continue: Escalate or cancel according to policy; financial outcome open"]
```

## Notes

- Related requirements: Section 13; EC-023. No silent change to settled total.
