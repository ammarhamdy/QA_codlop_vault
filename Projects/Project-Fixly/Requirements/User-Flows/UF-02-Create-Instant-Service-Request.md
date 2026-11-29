# UF-02: Create Instant Service Request

**Actor:** Customer  
**Goal:** Request service as soon as possible  
**Entry Point:** Service details / Request Now  
**Preconditions:** Customer authenticated  
**Postconditions:** Request ready for publication

## Main Flow

| #   | User Action                                | System Response                                                  |
| --- | ------------------------------------------ | ---------------------------------------------------------------- |
| 1   | Select category and service                | Record selection                                                 |
| 2   | Enter short title and detailed description | Record problem details                                           |
| 3   | Add photos or attachments                  | Associate evidence with request                                  |
| 4   | Specify expected materials and notes       | Record materials preference                                      |
| 5   | Select ASAP (as soon as possible)          | Record requested timing                                          |
| 6   | Choose golden warranty if enabled          | Record optional warranty choice                                  |
| 7   | Select address, map pin and access notes   | Record service location                                          |
| 8   | Review and submit                          | Continue to [[UF-04-Publish-Request-and-Match-Providers\|UF-04]] |

## Alternative / Error Flows

| ID  | At Step | Condition                             | Result                                                  |
| --- | ------- | ------------------------------------- | ------------------------------------------------------- |
| A1  | 5       | Customer selects a future appointment | Go to [[UF-03-Create-Scheduled-Service-Request\|UF-03]] |
| E2  | 7       | Location permission denied            | Provide manual alternative                              |
| E3  | 3       | Upload fails                          | EC-005; recovery details open                           |
| A4  | 7       | Map unavailable                       | EC-004; recovery details open                           |

## Diagram
```mermaid
flowchart TD
    S([Start]) --> N1["Select category and service"]
    N1 --> R1["Record selection"]
    R1 --> N2["Enter short title and detailed description"]
    N2 --> R2["Record problem details"]
    R2 --> N3["Add photos or attachments"]
    N3 --> R3["Associate evidence with request"]
    R3 --> N4["Specify expected materials and notes"]
    N4 --> R4["Record materials preference"]
    R4 --> N5["Select ASAP"]
    N5 --> R5["Record requested timing"]
    R5 --> N6["Choose golden warranty if enabled"]
    N6 --> R6["Record optional warranty choice"]
    R6 --> N7["Select address, map pin and access notes"]
    N7 --> R7["Record service location"]
    R7 --> N8["Review and submit"]
    N8 --> R8["Continue to UF-04"]
    R8 --> Z([End])
    N5 -.-> A1["Customer selects a future appointment: Go to UF-03"]
    N7 -.-> A2["Location permission denied: Provide manual alternative"]
    N3 -.-> A3["Upload fails: EC-005; recovery details open"]
    N7 -.-> A4["Map unavailable: EC-004; recovery details open"]
```

## Notes

- Related requirements: [[Fixly-Master-Analysis-v3.5# 8. إنشاء طلب خدمة|Section 8]]; 17B; CUS-020–026. Required fields and attachment limits need confirmation.
