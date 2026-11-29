# UF-01: Browse and Select Service

**Actor:** Customer  
**Goal:** Find the required service  
**Entry Point:** Home (CUS-010)  
**Preconditions:** App is accessible  
**Postconditions:** Service selected

## Main Flow

| #   | User Action     | System Response                                 |
| --- | --------------- | ----------------------------------------------- |
| 1   | Open Home       | Display categories, search and popular services |
| 2   | Select category | Display its services                            |
| 3   | Select service  | Display service details and price range         |
| 4   | Request service | Open request creation                           |

## Alternative / Error Flows

| ID | At Step | Condition | Result |
| --- | --- | --- | --- |
| A1 | 4 | Guest attempts a protected action | Request login and return to the same point |

## Diagram
```mermaid
flowchart TD
    START([Start]) --> ENTRY{"Entry type?"}

    ENTRY -->|Registered Customer| HOME["CUS-010 Home"]
    ENTRY -->|Guest| GUEST["APP-006 Guest Browse"]

    HOME --> BROWSE["Browse Home Content"]
    GUEST --> BROWSE

    BROWSE --> CAT["CUS-011 Categories"]
    CAT --> SERVICES["CUS-012 Services / Subcategories"]
    SERVICES --> DETAILS["CUS-013 Service Details / Price Range"]
    DETAILS --> REQUEST["Choose Start Request"]

    REQUEST --> AUTH{"Authenticated?"}

    AUTH -->|Yes| CREATE["CUS-020 Create Request"]
    AUTH -->|No: Guest| LOGIN_REQUIRED["APP-007 Login Required"]

    LOGIN_REQUIRED --> MOBILE["APP-004 Mobile Login"]
    MOBILE --> OTP["APP-005 OTP Verification"]

    OTP -->|Success| RETURN["Return to Same Browsing Point"]
    OTP -->|Expired OTP: E1| FAIL([End - Authentication Failed])

    RETURN --> REQUEST
    CREATE --> END([End - Service Selected])
```

## Notes

- Related requirements: [[Fixly-Master-Analysis-v3.5# 4. رحلة العميل — End-to-End|Section 4]]; CUS-010–013.

## Opening questions

1. هل يمكن ربط الخدمة بأكثر من قسم؟
2. ماذا يحدث إذا كان القسم لا يحتوي على خدمات؟
3. ما البيانات التي يجب عرضها في شاشة تفاصيل الخدمة؟
4.  هل يمكن أن يحتوي القسم على أقسام فرعية متعددة المستويات؟
5. هل المستخدم الجديد يستطيع تصفح الخدمات قبل التسجيل، أم يجب عليه اختيار «التصفح كضيف»؟
6. كيف يتم تحديد نطاق السعر المعروض للخدمة؟
7. هل اختيار الخدمة يحدد نوع الطلب تلقائيًا، أم يختاره العميل بشكل منفصل؟
8. متى يختار العميل «طلب الآن» أو «جدولة موعد»؟
9. هل يجب الاحتفاظ بالخدمة المختارة وجميع اختيارات العميل بعد تسجيل الدخول والعودة من شاشة التحقق؟


