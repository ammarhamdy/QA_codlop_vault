# UF-09: Pay for Service

**Actor:** Customer / System  
**Goal:** Pay and confirm order  
**Entry Point:** Checkout  
**Preconditions:** Accepted offer  
**Postconditions:** Verified payment and order confirmation

## Main Flow

| # | User Action | System Response |
| --- | --- | --- |
| 1 | Review checkout | Show service price, applicable charges, VAT, golden warranty and total |
| 2 | Choose available payment method and pay | Send payment to gateway |
| 3 | n/a | Verify success server-side and record transaction |
| 4 | n/a | Confirm order, record PAID and snapshot guarantee settings |
| 5 | n/a | Assign provider and notify both parties |
| 6 | Open order | Display confirmed order |

## Alternative / Error Flows

| ID | At Step | Condition | Result |
| --- | --- | --- | --- |
| E1 | 2 | Payment fails or captured but uncertain | Go to UF-10 |
| A2 | 3 | Duplicate callback | Do not duplicate financial transaction |
| A3 | 5 | Company provider | Assign technician through company workflow |
| A4 | 5 | Scheduled request | Go to UF-11 |

## Diagram
```mermaid
flowchart TD
    S([Start]) --> N1["Review checkout"]
    N1 --> R1["Show service price, applicable charges, VAT, golden warranty and total"]
    R1 --> N2["Choose available payment method and pay"]
    N2 --> R2["Send payment to gateway"]
    R2 --> N3["n/a"]
    N3 --> R3["Verify success server-side and record transaction"]
    R3 --> N4["n/a"]
    N4 --> R4["Confirm order, record PAID and snapshot guarantee settings"]
    R4 --> N5["n/a"]
    N5 --> R5["Assign provider and notify both parties"]
    R5 --> N6["Open order"]
    N6 --> R6["Display confirmed order"]
    R6 --> Z([End])
    N2 -.-> A1["Payment fails or captured but uncertain: Go to UF-10"]
    N3 -.-> A2["Duplicate callback: Do not duplicate financial transaction"]
    N5 -.-> A3["Company provider: Assign technician through company workflow"]
    N5 -.-> A4["Scheduled request: Go to UF-11"]
```

## Notes

- Related requirements: Section 11, 17, 17B/C; BR-010–011, BR-067. Golden warranty cannot be added after payment; basic guarantee adds no customer charge.
