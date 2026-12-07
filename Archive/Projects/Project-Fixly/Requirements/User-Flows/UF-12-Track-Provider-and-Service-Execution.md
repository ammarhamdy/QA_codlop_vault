# UF-12: Track Provider and Service Execution

**Actor:** Customer / Provider  
**Goal:** Track execution milestones  
**Entry Point:** Confirmed order  
**Preconditions:** Payment verified and provider assigned  
**Postconditions:** COMPLETION_REQUESTED

## Main Flow

| # | User Action | System Response |
| --- | --- | --- |
| 1 | Open confirmed order | Display provider details |
| 2 | Provider starts travel | Set PROVIDER_ON_THE_WAY; record time and elapsed travel |
| 3 | Provider arrives | Set PROVIDER_ARRIVED; record arrival time |
| 4 | Provider starts work | Set IN_PROGRESS; record start and elapsed work |
| 5 | Review tracking | Show estimated duration only if supplied in offer |
| 6 | Provider requests completion | Record end time and actual duration; go to UF-15 |

## Alternative / Error Flows

| ID | At Step | Condition | Result |
| --- | --- | --- | --- |
| A1 | 1 | Company order | Owner/dispatcher or automatic assignment; technician accepts; show name, photo and vehicle |
| E2 | 1 | Technician rejects or times out | Return task to owner for reassignment |
| A3 | 4 | Additional work needed | Go to UF-13 or UF-14 |
| A4 | 3–4 | No-show or unable to perform | EC-020–022; policy open |
| E5 | 2–6 | Connectivity lost | EC-037; recovery open |

## Diagram
```mermaid
flowchart TD
    S([Start]) --> N1["Open confirmed order"]
    N1 --> R1["Display provider details"]
    R1 --> N2["Provider starts travel"]
    N2 --> R2["Set PROVIDER_ON_THE_WAY; record time and elapsed travel"]
    R2 --> N3["Provider arrives"]
    N3 --> R3["Set PROVIDER_ARRIVED; record arrival time"]
    R3 --> N4["Provider starts work"]
    N4 --> R4["Set IN_PROGRESS; record start and elapsed work"]
    R4 --> N5["Review tracking"]
    N5 --> R5["Show estimated duration only if supplied in offer"]
    R5 --> N6["Provider requests completion"]
    N6 --> R6["Record end time and actual duration; go to UF-15"]
    R6 --> Z([End])
    N1 -.-> A1["Company order: Owner/dispatcher or automatic assignment; technician accepts; show name, photo and vehicle"]
    N1 -.-> A2["Technician rejects or times out: Return task to owner for reassignment"]
    N4 -.-> A3["Additional work needed: Go to UF-13 or UF-14"]
    N3 -.-> A4["No-show or unable to perform: EC-020–022; policy open"]
    N2 -.-> A5["Connectivity lost: EC-037; recovery open"]
```

## Notes

- Related requirements: Sections 6, 12, 14; CR-003/004. No admin-defined expected work duration.
