# UF-08: Accept Offer

**Actor:** Customer  
**Goal:** Select exactly one offer  
**Entry Point:** Accept Offer  
**Preconditions:** Valid offer exists  
**Postconditions:** OFFER_SELECTED then AWAITING_PAYMENT

## Main Flow

| # | User Action | System Response |
| --- | --- | --- |
| 1 | Select offer | Display offer details |
| 2 | Accept offer | Lock offer and revalidate request |
| 3 | n/a | Mark selected offer ACCEPTED; other offers no longer acceptable |
| 4 | n/a | Set OFFER_SELECTED then AWAITING_PAYMENT and notify provider |
| 5 | Open checkout | Go to UF-09 |

## Alternative / Error Flows

| ID | At Step | Condition | Result |
| --- | --- | --- | --- |
| E1 | 2 | Offer expired, withdrawn or revised | Revalidate; invalid offer cannot be accepted |
| A2 | 2 | Attempt to accept two offers including concurrent devices | Enforce one accepted offer |

## Diagram
```mermaid
flowchart TD
    S([Start]) --> N1["Select offer"]
    N1 --> R1["Display offer details"]
    R1 --> N2["Accept offer"]
    N2 --> R2["Lock offer and revalidate request"]
    R2 --> N3["n/a"]
    N3 --> R3["Mark selected offer ACCEPTED; other offers no longer acceptable"]
    R3 --> N4["n/a"]
    N4 --> R4["Set OFFER_SELECTED then AWAITING_PAYMENT and notify provider"]
    R4 --> N5["Open checkout"]
    N5 --> R5["Go to UF-09"]
    R5 --> Z([End])
    N2 -.-> A1["Offer expired, withdrawn or revised: Revalidate; invalid offer cannot be accepted"]
    N2 -.-> A2["Attempt to accept two offers including concurrent devices: Enforce one accepted offer"]
```

## Notes

- Related requirements: Sections 8–11; BR-009–010; EC-012–015.
