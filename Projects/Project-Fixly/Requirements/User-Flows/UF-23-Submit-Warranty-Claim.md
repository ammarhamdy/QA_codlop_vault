# UF-23: Submit Warranty Claim

**Actor:** Customer / Admin / Provider  
**Goal:** Repair same fault under purchased golden warranty  
**Entry Point:** Completed order with active warranty  
**Preconditions:** Paid in app; same fault; within warranty period  
**Postconditions:** Claim resolved or rejected

## Main Flow

| # | User Action | System Response |
| --- | --- | --- |
| 1 | Open warranty claim | Display claim form |
| 2 | Enter issue type, description and photos | Record claim evidence |
| 3 | Submit | Send for admin review |
| 4 | Admin reviews chat and before/after evidence | Determine same or new fault |
| 5 | Admin approves | Request free visit by original technician |
| 6 | Technician repairs | Close claim |

## Alternative / Error Flows

| ID | At Step | Condition | Result |
| --- | --- | --- | --- |
| A1 | 4 | New fault | Reject with written reason |
| E2 | 5 | Original technician refuses or fails to attend | Admin assigns alternative paid from held warranty |
| A3 | 5 | Alternative cost exceeds held amount | DEC-047 open |
| E4 | 6 | Alternative fails | Full or partial refund per admin decision |
| A5 | 3 | Concurrent dispute | Resolve dispute first |
| E6 | 1 | Warranty expired or not purchased | Not eligible |

## Diagram
```mermaid
flowchart TD
    S([Start]) --> N1["Open warranty claim"]
    N1 --> R1["Display claim form"]
    R1 --> N2["Enter issue type, description and photos"]
    N2 --> R2["Record claim evidence"]
    R2 --> N3["Submit"]
    N3 --> R3["Send for admin review"]
    R3 --> N4["Admin reviews chat and before/after evidence"]
    N4 --> R4["Determine same or new fault"]
    R4 --> N5["Admin approves"]
    N5 --> R5["Request free visit by original technician"]
    R5 --> N6["Technician repairs"]
    N6 --> R6["Close claim"]
    R6 --> Z([End])
    N4 -.-> A1["New fault: Reject with written reason"]
    N5 -.-> A2["Original technician refuses or fails to attend: Admin assigns alternative paid from held warranty"]
    N5 -.-> A3["Alternative cost exceeds held amount: DEC-047 open"]
    N6 -.-> A4["Alternative fails: Full or partial refund per admin decision"]
    N3 -.-> A5["Concurrent dispute: Resolve dispute first"]
    N1 -.-> A6["Warranty expired or not purchased: Not eligible"]
```

## Notes

- Related requirements: Section 17B; BR-031–038, 064–067; EC-042–045. Default 30 days after completion; acceptance window 48h. Unused amount distributed per snapshotted settings: provider, platform, half, percentage or fixed provider share.
