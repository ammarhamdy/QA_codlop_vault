# UF-05: Handle No Offers Received

**Actor:** Customer / System  
**Goal:** Provide alternatives when no offer arrives  
**Entry Point:** Offer window expires  
**Preconditions:** No offer received  
**Postconditions:** Customer chooses next action

## Main Flow

| # | User Action | System Response |
| --- | --- | --- |
| 1 | n/a | Set NO_OFFERS |
| 2 | Open request | Display no-offers message and available options |
| 3 | Choose extend, modify, schedule or cancel | Allow selected action |

## Alternative / Error Flows

| ID | At Step | Condition | Result |
| --- | --- | --- | --- |
| A1 | 3 | Schedule | Go to UF-03 |
| A2 | 3 | Cancel | Go to UF-18 |
| A3 | 3 | Extend or modify | Redistribution and extension limits need clarification |

## Diagram
```mermaid
flowchart TD
    S([Start]) --> N1["n/a"]
    N1 --> R1["Set NO_OFFERS"]
    R1 --> N2["Open request"]
    N2 --> R2["Display no-offers message and available options"]
    R2 --> N3["Choose extend, modify, schedule or cancel"]
    N3 --> R3["Allow selected action"]
    R3 --> Z([End])
    N3 -.-> A1["Schedule: Go to UF-03"]
    N3 -.-> A2["Cancel: Go to UF-18"]
    N3 -.-> A3["Extend or modify: Redistribution and extension limits need clarification"]
```

## Notes

- Related requirements: Section 8; CUS-028; EC-010–011.
