# UF-04: Publish Request and Match Providers

**Actor:** Customer / System  
**Goal:** Distribute request to eligible providers  
**Entry Point:** Submit request  
**Preconditions:** Request details complete  
**Postconditions:** PENDING until first offer

## Main Flow

| # | User Action | System Response |
| --- | --- | --- |
| 1 | Submit request | Set PENDING and notify customer |
| 2 | n/a | Find approved, active, online, matching, non-blocked providers within radius |
| 3 | n/a | Rank by distance and distribute in proximity waves |
| 4 | Open request | Display radar, notified provider count and remaining time |
| 5 | n/a (first offer) | Set OFFERS_RECEIVED and notify customer |
| 6 | n/a (more offers) | Append offers without changing status |
| 7 | Compare offers | Go to UF-06 |

## Alternative / Error Flows

| ID | At Step | Condition | Result |
| --- | --- | --- | --- |
| A1 | 3 | No offer in first wave | Expand according to settings |
| A2 | 4 | Window expires without offers | Go to UF-05 |
| A3 | 4 | Customer cancels while PENDING | Go to UF-18; free cancellation |
| E4 | 3 | Provider goes offline after distribution | EC-009; handling open |

## Diagram
```mermaid
flowchart TD
    S([Start]) --> N1["Submit request"]
    N1 --> R1["Set PENDING and notify customer"]
    R1 --> N2["n/a"]
    N2 --> R2["Find approved, active, online, matching, non-blocked providers within radius"]
    R2 --> N3["n/a"]
    N3 --> R3["Rank by distance and distribute in proximity waves"]
    R3 --> N4["Open request"]
    N4 --> R4["Display radar, notified provider count and remaining time"]
    R4 --> N5["n/a (first offer)"]
    N5 --> R5["Set OFFERS_RECEIVED and notify customer"]
    R5 --> N6["n/a (more offers)"]
    N6 --> R6["Append offers without changing status"]
    R6 --> N7["Compare offers"]
    N7 --> R7["Go to UF-06"]
    R7 --> Z([End])
    N3 -.-> A1["No offer in first wave: Expand according to settings"]
    N4 -.-> A2["Window expires without offers: Go to UF-05"]
    N4 -.-> A3["Customer cancels while PENDING: Go to UF-18; free cancellation"]
    N3 -.-> A4["Provider goes offline after distribution: EC-009; handling open"]
```

## Notes

- Related requirements: Sections 7–8; BR-005–007, BR-039–040, BR-050. Company distance uses nearest active available technician, live location during work or base otherwise. Offer submission itself is provider acceptance.
