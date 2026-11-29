# UF-06: Receive and Compare Offers

**Actor:** Customer  
**Goal:** Compare available offers  
**Entry Point:** Offer notification / Compare Offers  
**Preconditions:** OFFERS_RECEIVED  
**Postconditions:** Offer chosen for review or acceptance

## Main Flow

| # | User Action | System Response |
| --- | --- | --- |
| 1 | Open offers | Display price, provider name/type, photo/logo, rating, completed jobs, proximity, ETA and notes |
| 2 | Review offer | Display expected work duration only if provider supplied it |
| 3 | View profile or compare offers | Display provider and offer information |
| 4 | Choose chat or accept | Go to UF-07 or UF-08 |

## Alternative / Error Flows

| ID | At Step | Condition | Result |
| --- | --- | --- | --- |
| A1 | 1 | New offer arrives | Append and notify |
| A2 | 2 | Scheduled request | Show availability at appointment instead of ETA |
| E3 | 2 | Offer expired or withdrawn | Cannot accept invalid offer |
| A4 | 2 | Offer revised | Revalidate current offer; display behavior open |

## Diagram
```mermaid
flowchart TD
    S([Start]) --> N1["Open offers"]
    N1 --> R1["Display price, provider name/type, photo/logo, rating, completed jobs, proximity, ETA and notes"]
    R1 --> N2["Review offer"]
    N2 --> R2["Display expected work duration only if provider supplied it"]
    R2 --> N3["View profile or compare offers"]
    N3 --> R3["Display provider and offer information"]
    R3 --> N4["Choose chat or accept"]
    N4 --> R4["Go to UF-07 or UF-08"]
    R4 --> Z([End])
    N1 -.-> A1["New offer arrives: Append and notify"]
    N2 -.-> A2["Scheduled request: Show availability at appointment instead of ETA"]
    N2 -.-> A3["Offer expired or withdrawn: Cannot accept invalid offer"]
    N2 -.-> A4["Offer revised: Revalidate current offer; display behavior open"]
```

## Notes

- Related requirements: Section 9; CUS-030–033; BR-008–009, CR-004. Offer states: SUBMITTED, UPDATED, WITHDRAWN, EXPIRED, REJECTED, ACCEPTED.
