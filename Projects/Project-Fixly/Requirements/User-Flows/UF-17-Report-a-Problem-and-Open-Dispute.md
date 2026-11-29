# UF-17: Report a Problem and Open Dispute

**Actor:** Customer / Admin  
**Goal:** Resolve service complaint  
**Entry Point:** Report a Problem  
**Preconditions:** Order linked to complaint  
**Postconditions:** Dispute decision and closure

## Main Flow

| # | User Action | System Response |
| --- | --- | --- |
| 1 | Select reason, describe issue and attach evidence | Record dispute |
| 2 | Submit | Set DISPUTED for completion objection; stop timer; lock order if required |
| 3 | n/a | Freeze applicable funds |
| 4 | Admin reviews | Show order, payments, timeline, completion evidence and full chat |
| 5 | Admin decides | Refund, partial refund, provider release or other resolution |
| 6 | n/a | Close dispute and notify customer |

## Alternative / Error Flows

| ID | At Step | Condition | Result |
| --- | --- | --- | --- |
| A1 | 2 | Complaint within basic guarantee period | Freeze guarantee amount and period until decision |
| E2 | 2 | Basic guarantee expired but confirmation window remains | Handle from pending earnings |
| A3 | 4 | Concurrent golden warranty claim | Dispute first |

## Diagram
```mermaid
flowchart TD
    S([Start]) --> N1["Select reason, describe issue and attach evidence"]
    N1 --> R1["Record dispute"]
    R1 --> N2["Submit"]
    N2 --> R2["Set DISPUTED for completion objection; stop timer; lock order if required"]
    R2 --> N3["n/a"]
    N3 --> R3["Freeze applicable funds"]
    R3 --> N4["Admin reviews"]
    N4 --> R4["Show order, payments, timeline, completion evidence and full chat"]
    R4 --> N5["Admin decides"]
    N5 --> R5["Refund, partial refund, provider release or other resolution"]
    R5 --> N6["n/a"]
    N6 --> R6["Close dispute and notify customer"]
    R6 --> Z([End])
    N2 -.-> A1["Complaint within basic guarantee period: Freeze guarantee amount and period until decision"]
    N2 -.-> A2["Basic guarantee expired but confirmation window remains: Handle from pending earnings"]
    N4 -.-> A3["Concurrent golden warranty claim: Dispute first"]
```

## Notes

- Related requirements: Sections 14, 17C, 20; BR-025/063. Basic guarantee example 24h; provider may return to fix or admin assigns alternative using held amount.
