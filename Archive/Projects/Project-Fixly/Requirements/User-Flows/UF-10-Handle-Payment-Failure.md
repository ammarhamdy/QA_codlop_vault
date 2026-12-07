# UF-10: Handle Payment Failure

**Actor:** Customer / System  
**Goal:** Recover unsuccessful or uncertain payment  
**Entry Point:** Payment attempt  
**Preconditions:** Payment not verified  
**Postconditions:** Retry or reconcile/refund

## Main Flow

| # | User Action | System Response |
| --- | --- | --- |
| 1 | n/a (payment fails) | Keep order unconfirmed |
| 2 | Retry payment | Start new payment attempt |
| 3 | n/a (verified success) | Go to UF-09 |

## Alternative / Error Flows

| ID | At Step | Condition | Result |
| --- | --- | --- | --- |
| E1 | 1 | Money captured but confirmation failed | Reconcile; confirm if safe or initiate refund |
| A2 | 2 | Offer expires during retry | Policy needs clarification |

## Diagram
```mermaid
flowchart TD
    S([Start]) --> N1["n/a (payment fails)"]
    N1 --> R1["Keep order unconfirmed"]
    R1 --> N2["Retry payment"]
    N2 --> R2["Start new payment attempt"]
    R2 --> N3["n/a (verified success)"]
    N3 --> R3["Go to UF-09"]
    R3 --> Z([End])
    N1 -.-> A1["Money captured but confirmation failed: Reconcile; confirm if safe or initiate refund"]
    N2 -.-> A2["Offer expires during retry: Policy needs clarification"]
```

## Notes

- Related requirements: Section 11; EC-016/017/033; CUS-044.
