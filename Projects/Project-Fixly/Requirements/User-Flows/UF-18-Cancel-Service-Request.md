# UF-18: Cancel Service Request

**Actor:** Customer / Provider  
**Goal:** Cancel according to current stage  
**Entry Point:** Order cancellation  
**Preconditions:** Existing request  
**Postconditions:** Cancellation recorded with financial effect

## Main Flow

| # | User Action | System Response |
| --- | --- | --- |
| 1 | Open request and choose cancellation | Display applicable cancellation flow |
| 2 | Provide reason and submit | Record actor, reason and timestamp |
| 3 | n/a | Apply stage-specific policy and record refund, compensation and commission effect |

## Alternative / Error Flows

| ID | At Step | Condition | Result |
| --- | --- | --- | --- |
| A1 | 3 | PENDING | CANCELLED; free |
| A2 | 3 | Scheduled before free cancellation cutoff | Free under SCH-07; proposed cutoff 24h |
| A3 | 3 | Other stages | DEC-021 policy not finalized |

## Diagram
```mermaid
flowchart TD
    S([Start]) --> N1["Open request and choose cancellation"]
    N1 --> R1["Display applicable cancellation flow"]
    R1 --> N2["Provide reason and submit"]
    N2 --> R2["Record actor, reason and timestamp"]
    R2 --> N3["n/a"]
    N3 --> R3["Apply stage-specific policy and record refund, compensation and commission effect"]
    R3 --> Z([End])
    N3 -.-> A1["PENDING: CANCELLED; free"]
    N3 -.-> A2["Scheduled before free cancellation cutoff: Free under SCH-07; proposed cutoff 24h"]
    N3 -.-> A3["Other stages: DEC-021 policy not finalized"]
```

## Notes

- Related requirements: Section 19; CUS-077. Separate policies before acceptance, before payment, after payment before travel, on way, arrived, work started, after additional cost and dispute. No-show DEC-022; partial refund DEC-023.
