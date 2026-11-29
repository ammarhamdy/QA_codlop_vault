# UF-11: Confirm Service Appointment

**Actor:** Customer / System  
**Goal:** Confirm scheduled service  
**Entry Point:** Verified payment  
**Preconditions:** Scheduled request accepted and paid under applicable policy  
**Postconditions:** SCHEDULED

## Main Flow

| # | User Action | System Response |
| --- | --- | --- |
| 1 | Open confirmed appointment | Display appointment card and calendar option |
| 2 | n/a | Remind both parties 24 hours and one hour before appointment |
| 3 | n/a (appointment day) | Continue to UF-12 |

## Alternative / Error Flows

| ID | At Step | Condition | Result |
| --- | --- | --- | --- |
| A1 | 1 | Change appointment | Go to UF-24 |
| A2 | 1 | Cancel | Go to UF-18 |
| A3 | 3 | Provider unavailable before appointment | Reopen offers with priority and refund or alternative |
| A4 | 3 | Provider late or customer absent | No-show policy pending |

## Diagram
```mermaid
flowchart TD
    S([Start]) --> N1["Open confirmed appointment"]
    N1 --> R1["Display appointment card and calendar option"]
    R1 --> N2["n/a"]
    N2 --> R2["Remind both parties 24 hours and one hour before appointment"]
    R2 --> N3["n/a (appointment day)"]
    N3 --> R3["Continue to UF-12"]
    R3 --> Z([End])
    N1 -.-> A1["Change appointment: Go to UF-24"]
    N1 -.-> A2["Cancel: Go to UF-18"]
    N3 -.-> A3["Provider unavailable before appointment: Reopen offers with priority and refund or alternative"]
    N3 -.-> A4["Provider late or customer absent: No-show policy pending"]
```

## Notes

- Related requirements: Section 8A; CUS-078; EC-038–041; DEC-042 payment timing open.
