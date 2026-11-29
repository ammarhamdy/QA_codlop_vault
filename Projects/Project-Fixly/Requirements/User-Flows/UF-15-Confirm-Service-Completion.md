# UF-15: Confirm Service Completion

**Actor:** Customer / Provider  
**Goal:** Confirm completed work  
**Entry Point:** Completion notification / pending confirmation card  
**Preconditions:** Provider finished work  
**Postconditions:** COMPLETED

## Main Flow

| # | User Action | System Response |
| --- | --- | --- |
| 1 | Provider submits completion notes, available evidence and approved additions | Set COMPLETION_REQUESTED; notify customer; start confirmation and basic guarantee timers |
| 2 | Open order | Display actual start/end/duration separately from confirmation countdown, progress and automatic closing date |
| 3 | Tap Yes, work is done | Set COMPLETED and stop confirmation countdown |
| 4 | n/a | Release eligible earnings subject to guarantee holds; notify provider |
| 5 | Open completed order | Enable invoice and rating; start purchased golden warranty period |

## Alternative / Error Flows

| ID | At Step | Condition | Result |
| --- | --- | --- | --- |
| A1 | 3 | Report problem | Go to UF-17 |
| A2 | 3 | No response | Go to UF-16 |
| A3 | 4 | Basic guarantee still held | Keep held amount subject to guarantee rules |

## Diagram
```mermaid
flowchart TD
    S([Start]) --> N1["Provider submits completion notes, available evidence and approved additions"]
    N1 --> R1["Set COMPLETION_REQUESTED; notify customer; start confirmation and basic guarantee timers"]
    R1 --> N2["Open order"]
    N2 --> R2["Display actual start/end/duration separately from confirmation countdown, progress and automatic closing date"]
    R2 --> N3["Tap Yes, work is done"]
    N3 --> R3["Set COMPLETED and stop confirmation countdown"]
    R3 --> N4["n/a"]
    N4 --> R4["Release eligible earnings subject to guarantee holds; notify provider"]
    R4 --> N5["Open completed order"]
    N5 --> R5["Enable invoice and rating; start purchased golden warranty period"]
    R5 --> Z([End])
    N3 -.-> A1["Report problem: Go to UF-17"]
    N3 -.-> A2["No response: Go to UF-16"]
    N4 -.-> A3["Basic guarantee still held: Keep held amount subject to guarantee rules"]
```

## Notes

- Related requirements: Sections 14, 17C; BR-041–045. Basic guarantee begins at provider completion request, not customer confirmation.
