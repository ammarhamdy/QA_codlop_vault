# UF-03: Create Scheduled Service Request

**Actor:** Customer  
**Goal:** Request service at a future time  
**Entry Point:** Schedule Appointment / request timing  
**Preconditions:** Customer authenticated  
**Postconditions:** Scheduled request ready for publication

## Main Flow

| #   | User Action                                                    | System Response                                            |
| --- | -------------------------------------------------------------- | ---------------------------------------------------------- |
| 1   | Select service and enter problem details, photos and materials | Record request details                                     |
| 2   | Choose date                                                    | Apply configured minimum and maximum advance booking       |
| 3   | Choose time slot or specific hour                              | Apply configured working hours                             |
| 4   | Review location and request                                    | Display summary                                            |
| 5   | Submit                                                         | Go to [[UF-04-Publish-Request-and-Match-Providers\|UF-04]] |

## Alternative / Error Flows

| ID | At Step | Condition | Result |
| --- | --- | --- | --- |
| A1 | 2–3 | Date or time outside configured limits | Reject invalid appointment |
| A2 | 3 | Request previous provider first | Proposed option, DEC-041 |

## Diagram
```mermaid
flowchart TD
    S([Start]) --> N1["Select service and enter problem details, photos and materials"]
    N1 --> R1["Record request details"]
    R1 --> N2["Choose date"]
    N2 --> R2["Apply configured minimum and maximum advance booking"]
    R2 --> N3["Choose time slot or specific hour"]
    N3 --> R3["Apply configured working hours"]
    R3 --> N4["Review location and request"]
    N4 --> R4["Display summary"]
    R4 --> N5["Submit"]
    N5 --> R5["Go to UF-04"]
    R5 --> Z([End])
    N2 -.-> A1["Date or time outside configured limits: Reject invalid appointment"]
    N3 -.-> A2["Request previous provider first: Proposed option, DEC-041"]
```

## Notes

- Related requirements: [[Fixly-Master-Analysis-v3.5# 8. إنشاء طلب خدمة|Section 8A]]; SCH-01–10. 
- Proposed values: minimum 2h, maximum 30 days, 8 AM–10 PM, 2h slots, offers end 12h before appointment, travel buffer 60 minutes. Previous-provider exclusive window 30 minutes is proposed مقترح. Payment timing DEC-042 remains open.
