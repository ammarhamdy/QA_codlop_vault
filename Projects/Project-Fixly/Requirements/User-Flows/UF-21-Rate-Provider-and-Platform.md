# UF-21: Rate Provider and Platform

**Actor:** Customer  
**Goal:** Rate completed service and app  
**Entry Point:** Completed order  
**Preconditions:** COMPLETED  
**Postconditions:** Ratings recorded

## Main Flow

| # | User Action | System Response |
| --- | --- | --- |
| 1 | Open rating | Display provider rating option |
| 2 | Select 1–5 and enter comment | Record provider rating |
| 3 | Rate app experience | Record separate platform rating |

## Alternative / Error Flows

| ID | At Step | Condition | Result |
| --- | --- | --- | --- |
| A1 | 1 | Order not completed | Provider rating not allowed |
| A2 | 1 | Automatically completed | Rating available for configured period, default 7 days |
| E3 | 1 | Rating period expired after auto-completion | Rating closed |
| A4 | 3 | Rating reported | Admin may moderate report |

## Diagram
```mermaid
flowchart TD
    S([Start]) --> N1["Open rating"]
    N1 --> R1["Display provider rating option"]
    R1 --> N2["Select 1–5 and enter comment"]
    N2 --> R2["Record provider rating"]
    R2 --> N3["Rate app experience"]
    N3 --> R3["Record separate platform rating"]
    R3 --> Z([End])
    N1 -.-> A1["Order not completed: Provider rating not allowed"]
    N1 -.-> A2["Automatically completed: Rating available for configured period, default 7 days"]
    N1 -.-> A3["Rating period expired after auto-completion: Rating closed"]
    N3 -.-> A4["Rating reported: Admin may moderate report"]
```

## Notes

- Related requirements: Section 15; BR-024/045; CUS-062/063. Edit/delete and comment requirements open.
