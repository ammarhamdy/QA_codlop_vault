# UF-13: Approve Additional Cost

**Actor:** Customer / Provider  
**Goal:** Approve additional scope explicitly  
**Entry Point:** Additional cost notification  
**Preconditions:** IN_PROGRESS  
**Postconditions:** Paid addition included in total

## Main Flow

| # | User Action | System Response |
| --- | --- | --- |
| 1 | Provider submits reason, item/work description, amount and optional attachment | Record request and notify customer |
| 2 | Review additional cost | Display details |
| 3 | Approve | Record explicit approval |
| 4 | Pay if required | Verify payment |
| 5 | n/a | Add paid amount to order total and notify provider |
| 6 | Continue service | Resume execution |

## Alternative / Error Flows

| ID | At Step | Condition | Result |
| --- | --- | --- | --- |
| E1 | 3 | Customer rejects | Go to UF-14 |
| E2 | 4 | Payment fails | Do not treat amount as paid; recovery open |

## Diagram
```mermaid
flowchart TD
    S([Start]) --> N1["Provider submits reason, item/work description, amount and optional attachment"]
    N1 --> R1["Record request and notify customer"]
    R1 --> N2["Review additional cost"]
    N2 --> R2["Display details"]
    R2 --> N3["Approve"]
    N3 --> R3["Record explicit approval"]
    R3 --> N4["Pay if required"]
    N4 --> R4["Verify payment"]
    R4 --> N5["n/a"]
    N5 --> R5["Add paid amount to order total and notify provider"]
    R5 --> N6["Continue service"]
    N6 --> R6["Resume execution"]
    R6 --> Z([End])
    N3 -.-> A1["Customer rejects: Go to UF-14"]
    N4 -.-> A2["Payment fails: Do not treat amount as paid; recovery open"]
```

## Notes

- Related requirements: Section 13; BR-014–016; CUS-054/055.
