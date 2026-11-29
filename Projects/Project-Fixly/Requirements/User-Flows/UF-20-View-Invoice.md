# UF-20: View Invoice

**Actor:** Customer  
**Goal:** Review paid transaction  
**Entry Point:** Order details  
**Preconditions:** Paid transaction exists  
**Postconditions:** Invoice displayed

## Main Flow

| # | User Action | System Response |
| --- | --- | --- |
| 1 | Open invoice | Show invoice/receipt number, order ID, customer, provider and service |
| 2 | Review amounts | Show base amount, approved additions, applicable taxes/fees, future discounts if any and total paid |
| 3 | Review payment | Show reference, date and status; separate golden warranty line if purchased; basic guarantee information |

## Alternative / Error Flows

| ID | At Step | Condition | Result |
| --- | --- | --- | --- |
| A1 | 3 | Refund issued | Credit note; preserve original invoice |

## Diagram
```mermaid
flowchart TD
    S([Start]) --> N1["Open invoice"]
    N1 --> R1["Show invoice/receipt number, order ID, customer, provider and service"]
    R1 --> N2["Review amounts"]
    N2 --> R2["Show base amount, approved additions, applicable taxes/fees, future discounts if any and total paid"]
    R2 --> N3["Review payment"]
    N3 --> R3["Show reference, date and status; separate golden warranty line if purchased; basic guarantee information"]
    R3 --> Z([End])
    N3 -.-> A1["Refund issued: Credit note; preserve original invoice"]
```

## Notes

- Related requirements: Section 16, 17B/C; CUS-061. Invoice per paid transaction; bilingual simplified tax invoice and QR specified; tax model pending DEC-014/045/046.
