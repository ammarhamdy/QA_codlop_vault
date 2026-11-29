# UF-07: Chat and Negotiate

**Actor:** Customer / Provider  
**Goal:** Discuss scope and price  
**Entry Point:** Chat from offer  
**Preconditions:** Offer exists, subject to chat policy  
**Postconditions:** Agreement remains formalized through offer

## Main Flow

| # | User Action | System Response |
| --- | --- | --- |
| 1 | Open chat | Display request-bound conversation |
| 2 | Send text, images or permitted attachments | Record messages and evidence |
| 3 | Discuss revised price | Do not silently change financial agreement |
| 4 | Review formal revised offer if allowed | Use formal offer revision before payment |

## Alternative / Error Flows

| ID | At Step | Condition | Result |
| --- | --- | --- | --- |
| E1 | 2 | Attachment fails or abusive content | EC-031/032; handling open |
| A2 | 3 | No agreement | Customer may compare other offers |

## Diagram
```mermaid
flowchart TD
    S([Start]) --> N1["Open chat"]
    N1 --> R1["Display request-bound conversation"]
    R1 --> N2["Send text, images or permitted attachments"]
    N2 --> R2["Record messages and evidence"]
    R2 --> N3["Discuss revised price"]
    N3 --> R3["Do not silently change financial agreement"]
    R3 --> N4["Review formal revised offer if allowed"]
    N4 --> R4["Use formal offer revision before payment"]
    R4 --> Z([End])
    N2 -.-> A1["Attachment fails or abusive content: EC-031/032; handling open"]
    N3 -.-> A2["No agreement: Customer may compare other offers"]
```

## Notes

- Related requirements: Section 10; BR-012–013, BR-023. Chat start and retention policy require approval; admin access permission-based and audited.
