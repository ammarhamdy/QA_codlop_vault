# UF-19: Refund Processing

**Actor:** System / Admin  
**Goal:** Return approved amount  
**Entry Point:** Cancellation, dispute or payment reconciliation  
**Preconditions:** Refund entitlement established  
**Postconditions:** Refund result recorded

## Main Flow

| # | User Action | System Response |
| --- | --- | --- |
| 1 | n/a | Determine approved refund amount |
| 2 | n/a | Initiate refund workflow and record financial reference |
| 3 | n/a | Record result and notify customer |
| 4 | Open order | View refund update |

## Alternative / Error Flows

| ID | At Step | Condition | Result |
| --- | --- | --- | --- |
| E1 | 2 | Partial refund failure | EC-027; recovery open |
| A2 | 1 | Partial refund | Calculation policy DEC-023 open |

## Diagram
```mermaid
flowchart TD
    S([Start]) --> N1["n/a"]
    N1 --> R1["Determine approved refund amount"]
    R1 --> N2["n/a"]
    N2 --> R2["Initiate refund workflow and record financial reference"]
    R2 --> N3["n/a"]
    N3 --> R3["Record result and notify customer"]
    R3 --> N4["Open order"]
    N4 --> R4["View refund update"]
    R4 --> Z([End])
    N2 -.-> A1["Partial refund failure: EC-027; recovery open"]
    N1 -.-> A2["Partial refund: Calculation policy DEC-023 open"]
```

## Notes

- Related requirements: Sections 11, 16, 19–20. REFUND_PENDING and REFUNDED exist; detailed partial-refund transitions open. Credit note required; original invoices not deleted.
