# UF-16: Automatic Service Completion

**Actor:** System  
**Goal:** Close unanswered completion request  
**Entry Point:** Completion requested  
**Preconditions:** No confirmation or open dispute  
**Postconditions:** COMPLETED; completed_by = SYSTEM

## Main Flow

| # | User Action | System Response |
| --- | --- | --- |
| 1 | n/a | Start configured confirmation window |
| 2 | n/a (midpoint) | Send first reminder |
| 3 | n/a (two hours before expiry by default) | Send second reminder |
| 4 | n/a (expiry) | Verify no confirmation or dispute; complete automatically |
| 5 | n/a | Release eligible earnings and notify customer |
| 6 | Open completed order | Show automatically completed badge and rating option |
| 7 | n/a (rating window expires) | Close rating if not submitted |

## Alternative / Error Flows

| ID | At Step | Condition | Result |
| --- | --- | --- | --- |
| A1 | 1–4 | Customer confirms | Go to UF-15 |
| A2 | 1–4 | Customer disputes | Stop timer; go to UF-17 |

## Diagram
```mermaid
flowchart TD
    S([Start]) --> N1["n/a"]
    N1 --> R1["Start configured confirmation window"]
    R1 --> N2["n/a (midpoint)"]
    N2 --> R2["Send first reminder"]
    R2 --> N3["n/a (two hours before expiry by default)"]
    N3 --> R3["Send second reminder"]
    R3 --> N4["n/a (expiry)"]
    N4 --> R4["Verify no confirmation or dispute; complete automatically"]
    R4 --> N5["n/a"]
    N5 --> R5["Release eligible earnings and notify customer"]
    R5 --> N6["Open completed order"]
    N6 --> R6["Show automatically completed badge and rating option"]
    R6 --> N7["n/a (rating window expires)"]
    N7 --> R7["Close rating if not submitted"]
    R7 --> Z([End])
    N1 -.-> A1["Customer confirms: Go to UF-15"]
    N1 -.-> A2["Customer disputes: Stop timer; go to UF-17"]
```

## Notes

- Related requirements: Section 14; BR-041–045. Example window 48h; default post-auto-completion rating window 7 days; settings configurable.
