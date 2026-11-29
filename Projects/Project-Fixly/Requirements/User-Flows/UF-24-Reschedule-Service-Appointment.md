# UF-24: Reschedule Service Appointment

**Actor:** Customer / Provider  
**Goal:** Change confirmed appointment  
**Entry Point:** Appointment details  
**Preconditions:** Confirmed appointment  
**Postconditions:** New appointment agreed

## Main Flow

| # | User Action | System Response |
| --- | --- | --- |
| 1 | Request new appointment | Validate schedule and conflicts |
| 2 | Submit change | Request other party approval |
| 3 | Other party approves | Apply agreed appointment change |

## Alternative / Error Flows

| ID | At Step | Condition | Result |
| --- | --- | --- | --- |
| E1 | 1 | Conflicting appointment | Do not approve conflict |
| A2 | 2 | Other party refuses | No agreed change |
| A3 | 3 | Outside free change period | Financial policy open |

## Diagram
```mermaid
flowchart TD
    S([Start]) --> N1["Request new appointment"]
    N1 --> R1["Validate schedule and conflicts"]
    R1 --> N2["Submit change"]
    N2 --> R2["Request other party approval"]
    R2 --> N3["Other party approves"]
    N3 --> R3["Apply agreed appointment change"]
    R3 --> Z([End])
    N1 -.-> A1["Conflicting appointment: Do not approve conflict"]
    N2 -.-> A2["Other party refuses: No agreed change"]
    N3 -.-> A3["Outside free change period: Financial policy open"]
```

## Notes

- Related requirements: Section 8A; SCH-05/06; EC-039. Proposed free change cutoff 24h; travel buffer 60 minutes.
