# DATA FLOW DIAGRAMS — Module Kế toán & Thuế CrossShip

> **Mã tài liệu:** DFD-CS-ACCT-001 | **Phiên bản:** v1.0 | **Ngày:** 2026-05-12
> **Notation:** Mermaid (render được trên GitHub, GitLab, VS Code, Obsidian)
> **Related:** [BRD](BRD-KE-TOAN-THUE.md) · [Use Cases](USE-CASES-KE-TOAN.md) · [UML Diagrams](UML-DIAGRAMS-KE-TOAN.md)

---

## MỤC LỤC

1. [Context Diagram (Level 0)](#1-context-diagram-level-0)
2. [Top-level DFD (Level 1)](#2-top-level-dfd-level-1)
3. [DFD chi tiết — Tính giá & sinh đơn hàng](#3-dfd-chi-tiết--tính-giá--sinh-đơn-hàng)
4. [DFD chi tiết — Sinh hóa đơn](#4-dfd-chi-tiết--sinh-hóa-đơn)
5. [DFD chi tiết — Thanh toán & Công nợ](#5-dfd-chi-tiết--thanh-toán--công-nợ)
6. [DFD chi tiết — Báo cáo P&L 1 xe](#6-dfd-chi-tiết--báo-cáo-pl-1-xe)
7. [Sequence Diagram — End-to-end](#7-sequence-diagram--end-to-end)
8. [ERD — Entities mới đề xuất](#8-erd--entities-mới-đề-xuất)
9. [State Machine — Invoice Lifecycle](#9-state-machine--invoice-lifecycle)
10. [Activity Diagram — Cron Cảnh báo Công nợ](#10-activity-diagram--cron-cảnh-báo-công-nợ)

---

## 1. CONTEXT DIAGRAM (Level 0)

Mô tả ranh giới hệ thống và các actor bên ngoài.

```mermaid
graph TB
    Sales["Sales - CSKH"]
    KeToan["Kế toán viên"]
    KTT["Kế toán trưởng"]
    KhoTQ["Quản lý kho TQ"]
    KhoVN["Quản lý kho VN"]
    Customer["Khách hàng"]
    GD["Giám đốc"]

    System["CROSSSHIP<br/>Module Kế toán-Thuế"]

    EInvoice["E-Invoice Provider<br/>Viettel - MISA"]
    Bank["Ngân hàng<br/>Sao kê"]
    VCB["API Vietcombank<br/>Tỷ giá"]
    CQT["Tổng cục Thuế"]

    Sales -->|"Tạo Order, tra cứu giá"| System
    KeToan -->|"Cập nhật tỷ giá, ghi nhận TT"| System
    KTT -->|"Cấu hình thuế, duyệt báo cáo"| System
    KhoTQ -->|"Cập nhật trạng thái Package"| System
    KhoVN -->|"Cập nhật trạng thái Batch"| System
    GD -->|"Xem dashboard PnL"| System
    Customer -->|"Thanh toán"| System

    System -->|"Gửi HĐ điện tử"| EInvoice
    EInvoice -->|"Trả mã CQT"| System
    System -.->|"Đối soát"| Bank
    VCB -->|"Tỷ giá daily"| System
    EInvoice -->|"Forward"| CQT

    style System fill:#4A90E2,stroke:#2E5C8A,stroke-width:3px,color:#fff
    style EInvoice fill:#F5A623,color:#fff
    style VCB fill:#F5A623,color:#fff
    style Bank fill:#F5A623,color:#fff
    style CQT fill:#D0021B,color:#fff
```

**Mô tả:**
- **7 actors nội bộ** tương tác với hệ thống qua API/UI.
- **4 hệ thống bên ngoài** (e-Invoice, Bank, Vietcombank, CQT) tích hợp một phần (Phase 3-4).

---

## 2. TOP-LEVEL DFD (Level 1)

```mermaid
flowchart LR
    subgraph Inputs["INPUT"]
        I1["Order Request"]
        I2["Payment Confirmation"]
        I3["Master Data Updates"]
        I4["Warehouse Events"]
    end

    subgraph Processes["PROCESS"]
        P1["1.0<br/>Tính giá +<br/>Tạo Order"]
        P2["2.0<br/>Sinh Hóa đơn"]
        P3["3.0<br/>Ghi nhận<br/>Thanh toán"]
        P4["4.0<br/>Theo dõi<br/>Công nợ"]
        P5["5.0<br/>Tính PnL"]
        P6["6.0<br/>Quản lý<br/>Master Data"]
    end

    subgraph Stores["DATA STORES"]
        D1[("D1: Orders")]
        D2[("D2: Invoices")]
        D3[("D3: Payments")]
        D4[("D4: VehicleCostStandard")]
        D5[("D5: ExchangeRate")]
        D6[("D6: TaxRateConfig")]
        D7[("D7: Batches")]
    end

    subgraph Outputs["OUTPUT"]
        O1["Order Confirmation"]
        O2["Invoice PDF-XML"]
        O3["Payment Receipt"]
        O4["Aging Report"]
        O5["PnL Report"]
        O6["Overdue Alerts"]
    end

    I1 --> P1
    P6 --> D4
    P6 --> D5
    P6 --> D6
    D4 --> P1
    D5 --> P1
    D6 --> P1
    P1 --> D1
    P1 --> O1

    D1 -->|"Order Completed event"| P2
    D6 --> P2
    P2 --> D2
    P2 --> O2

    I2 --> P3
    D2 --> P3
    P3 --> D3
    P3 --> O3

    D2 --> P4
    D3 --> P4
    P4 --> O4
    P4 --> O6

    D1 --> P5
    D2 --> P5
    D3 --> P5
    D7 --> P5
    D4 --> P5
    P5 --> O5

    I3 --> P6
    I4 -.->|"trigger"| P2

    style P1 fill:#7ED321,color:#fff
    style P2 fill:#7ED321,color:#fff
    style P3 fill:#7ED321,color:#fff
    style P4 fill:#7ED321,color:#fff
    style P5 fill:#7ED321,color:#fff
    style P6 fill:#9013FE,color:#fff
```

**6 process chính** chia làm 2 nhóm:
- **P1-P5:** Transactional (theo Order lifecycle)
- **P6:** Master data management (admin)

---

## 3. DFD CHI TIẾT — TÍNH GIÁ & SINH ĐƠN HÀNG

Diễn giải **Process 1.0** — quy tắc tính cước/thuế khi tạo Order.

```mermaid
flowchart TD
    Start(["Sales tạo Order"]) --> Input["Input: TransportType, KG, M3,<br/>HsCode, Items, AgencyId"]

    Input --> CheckType{"TransportType?"}

    CheckType -->|"TMĐT hoặc Tiểu ngạch"| FreightOnly["Tính chỉ:<br/>Cước VC + VAT 8% + Phí phát sinh"]
    CheckType -->|"Chính ngạch hoặc TMĐT-VAT"| FullCalc["Full calculation"]

    FreightOnly --> Freight1["Cước = MAX(KG x pricePerKg, M3 x pricePerBlock)"]

    FullCalc --> Lookup1["Lookup ExchangeRate<br/>theo ngày tạo"]
    Lookup1 -.-> ER[("D5: ExchangeRate")]
    Lookup1 --> Lookup2["Lookup TaxRateConfig<br/>theo HsCode và ngày"]
    Lookup2 -.-> TR[("D6: TaxRateConfig")]

    Lookup2 --> Snap["Snapshot:<br/>ExchangeRateSnapshot<br/>VatRate, ImportTaxRate"]

    Snap --> Calc1["Tiền hàng = Σ Qty x UnitPrice_CNY x Rate"]
    Calc1 --> Calc2["Cước Trung-Việt = MAX(KG x pkg, M3 x pblock)"]
    Calc2 --> Calc3["Cước nội địa VN = MAX(KG x 5K, M3 x 500K)"]
    Calc3 --> Calc4["Ủy thác = Tiền hàng x 1%"]
    Calc4 --> Calc5["Kiểm định nhập tay nếu có"]
    Calc5 --> Calc6["Thuế NK = Tiền hàng x ImportTaxRate"]
    Calc6 --> Calc7["VAT = (Subtotal + Freight + UT + Inspection + ImportTax) x VatRate"]
    Calc7 --> Calc8["TotalCost = tất cả các khoản trừ Deposit"]

    Freight1 --> Save
    Calc8 --> Save["Lưu Order với pricing snapshot"]

    Save -.-> ORD[("D1: Orders")]
    Save --> Event["Emit: OrderCreatedEvent"]
    Event --> EndNode(["Trả OrderId và Pricing breakdown"])

    style FullCalc fill:#F5A623,color:#fff
    style FreightOnly fill:#7ED321,color:#fff
    style Save fill:#4A90E2,color:#fff
```

**Lưu ý nghiệp vụ:**
- **Snapshot bắt buộc:** Tỷ giá + tỉ lệ thuế phải lưu cứng vào Order tại thời điểm tạo — bảo vệ khỏi việc đổi config sau này.
- **Quy tắc MAX(KG, M³):** Áp dụng cho cả cước Trung-Việt và cước nội địa.

---

## 4. DFD CHI TIẾT — SINH HÓA ĐƠN

Diễn giải **Process 2.0** — flow tự động sinh Invoice.

```mermaid
flowchart TD
    Trigger{{"Trigger: OrderChangeStatusEvent<br/>Status = Completed"}} --> Check1{"Order đã có<br/>Invoice?"}

    Check1 -->|"Có"| Skip(["Skip - idempotent"])
    Check1 -->|"Chưa"| Check2{"CustomerSegment?"}

    Check2 -->|"Retail hoặc Lot"| Single["1 Order = 1 Invoice"]
    Check2 -->|"FullTruck"| Group["Tìm các Order cùng BatchId<br/>chưa có Invoice"]

    Group --> Aggregate["Aggregate dòng Invoice<br/>theo OrderItem"]

    Single --> GenNumber["Sinh InvoiceNumber<br/>HĐ-yyyyMM-seq-D5"]
    Aggregate --> GenNumber

    GenNumber --> Pull["Pull pricing snapshot<br/>từ Order"]
    Pull -.-> ORD[("D1: Orders")]

    Pull --> Compose["Compose Invoice:<br/>- InvoiceLines từ OrderItems<br/>- Subtotal, Freight, Taxes<br/>- AmountPaid = Σ Deposit nếu có<br/>- DueDate = IssueDate + 15 ngày"]

    Compose -.-> PAY[("D3: Payments")]
    Compose --> Save["Save Invoice<br/>Status = Issued"]
    Save -.-> INV[("D2: Invoices")]

    Save --> Decide{"E-Invoice<br/>provider configured?"}

    Decide -->|"Yes"| Sign["Ký số + Gửi CQT<br/>via IEInvoiceProvider"]
    Decide -->|"No, Phase 1-2"| GenPDF["Sinh PDF nội bộ"]

    Sign --> Wait["Chờ callback<br/>từ provider"]
    Wait --> SaveCQT["Lưu MaCQT,<br/>SignedXmlPath"]
    SaveCQT --> Notify

    GenPDF --> Notify["Notify Sales + Customer<br/>via Email - SMS"]
    Notify --> EndNode(["Done"])

    style Single fill:#7ED321,color:#fff
    style Group fill:#F5A623,color:#fff
    style Sign fill:#9013FE,color:#fff
    style Save fill:#4A90E2,color:#fff
```

**Lưu ý:**
- **Idempotency:** Check Invoice đã tồn tại để event không tạo trùng (kể cả khi event replay).
- **FullTruck gộp nhiều Order:** Excel `RV PM.xlsx` sheet "Mẫu thu khách" khối 3 thể hiện 1 hóa đơn cho 13 dòng/xe.
- **DueDate mặc định +15 ngày** (config được).

---

## 5. DFD CHI TIẾT — THANH TOÁN & CÔNG NỢ

Diễn giải **Process 3.0 + 4.0** — workflow ghi nhận thanh toán.

```mermaid
flowchart TD
    subgraph Inputs["INPUT SOURCES"]
        Manual["Kế toán nhập tay"]
        Bank["Sao kê NH upload"]
        Gateway["Payment Gateway<br/>webhook"]
    end

    Inputs --> Validate["Validate: InvoiceId tồn tại,<br/>Amount lớn hơn 0, Currency match"]

    Validate -->|"Fail"| Reject(["Reject + Log"])
    Validate -->|"OK"| CheckType{"PaymentType?"}

    CheckType -->|"Deposit cọc"| Deposit["Tạo PaymentTransaction<br/>Type = Deposit"]
    CheckType -->|"Payment thanh toán"| Payment["Tạo PaymentTransaction<br/>Type = Payment"]
    CheckType -->|"Refund hoàn"| Refund["Tạo PaymentTransaction<br/>Type = Refund, Amount âm"]

    Deposit --> PAY[("D3: Payments")]
    Payment --> PAY
    Refund --> PAY

    Deposit --> Sum["Σ PaymentAmount<br/>của Invoice"]
    Payment --> Sum
    Refund --> Sum
    Sum --> Update["Update Invoice.AmountPaid"]
    Update -.-> INV[("D2: Invoices")]

    Update --> Calc["Tính PaymentStatus"]
    Calc --> CheckPaid{"AmountPaid lớn hơn<br/>hoặc bằng TotalAmount?"}

    CheckPaid -->|"Yes"| Paid["Status = Paid"]
    CheckPaid -->|"No"| CheckPartial{"AmountPaid lớn hơn 0?"}

    CheckPartial -->|"Yes"| Partial["Status = PartiallyPaid"]
    CheckPartial -->|"No"| CheckDue{"DueDate đã qua?"}

    CheckDue -->|"Yes"| Overdue["Status = Overdue"]
    CheckDue -->|"No"| Unpaid["Status = Unpaid"]

    Overdue --> CheckDays{"Quá hạn trên 60 ngày?"}
    CheckDays -->|"Yes"| BadDebt["Status = BadDebt"]
    CheckDays -->|"No"| Keep["Giữ Overdue"]

    Paid --> Emit["Emit:<br/>InvoicePaymentStatusChangedEvent"]
    Partial --> Emit
    Unpaid --> Emit
    Overdue --> Emit
    BadDebt --> Emit
    Keep --> Emit
    Emit --> Notify["Notify Sales hoặc Manager<br/>nếu Overdue hoặc BadDebt"]
    Notify --> EndNode(["Done"])

    style Paid fill:#7ED321,color:#fff
    style Partial fill:#F8E71C,color:#000
    style Overdue fill:#F5A623,color:#fff
    style BadDebt fill:#D0021B,color:#fff
```

**Lưu ý:**
- **Append-only:** PaymentTransaction không bao giờ update — sai thì tạo Refund hoàn.
- **PaymentStatus auto:** Không cho phép user set thủ công — derived từ amount + date.

---

## 6. DFD CHI TIẾT — BÁO CÁO P&L 1 XE

Diễn giải **Process 5.0** — Lợi nhuận theo Batch.

```mermaid
flowchart LR
    User(["Manager request<br/>PnL Batch FB7179"]) --> API["GET api/reports/batch-pnl<br/>batchId=X"]

    API --> Q1["Query 1: Revenue"]
    Q1 -.-> INV[("D2: Invoices<br/>WHERE BatchId = X")]
    Q1 --> R1["Σ TotalAmount"]

    API --> Q2["Query 2: Standard Cost"]
    Q2 -.-> VCS[("D4: VehicleCostStandard<br/>WHERE VehicleType = X")]
    Q2 --> R2["Σ Amount x NumberOfStops"]

    API --> Q3["Query 3: Actual Cost"]
    Q3 -.-> BCB[("BatchCostBreakdown<br/>WHERE BatchId = X")]
    Q3 --> R3["Σ ActualAmount"]

    API --> Q4["Query 4: Internal Cost"]
    Q4 --> R4["Lương, văn phòng,<br/>allocate per batch"]

    R1 --> Combine["Compose Report"]
    R2 --> Combine
    R3 --> Combine
    R4 --> Combine

    Combine --> Compute["Compute:<br/>GrossProfit = Revenue trừ ActualCost<br/>NetProfit = GrossProfit trừ InternalCost<br/>Variance = ActualCost trừ StandardCost<br/>Margin = NetProfit chia Revenue x 100"]

    Compute --> Format{"Output format?"}
    Format -->|"JSON"| Json["Trả JSON cho dashboard"]
    Format -->|"Excel"| Excel["Export xlsx"]
    Format -->|"PDF"| PDF["Export pdf"]

    Json --> EndNode(["Response"])
    Excel --> EndNode
    PDF --> EndNode

    style Combine fill:#4A90E2,color:#fff
    style Compute fill:#7ED321,color:#fff
```

**Performance:**
- 4 query song song (NFR-1: < 5s).
- Cache theo `batchId + period` 5 phút.

---

## 7. SEQUENCE DIAGRAM — END-TO-END

Toàn bộ vòng đời 1 đơn Chính ngạch từ tạo Order → thanh toán.

```mermaid
sequenceDiagram
    autonumber
    actor Sales
    actor Customer
    actor KeToan
    participant API
    participant DomainSvc
    participant DB
    participant EventBus
    participant InvoiceHandler
    participant EInvoiceSvc
    participant Notifier

    Note over Sales,Notifier: PHASE 1 - Tạo Order

    Sales->>API: POST orders transportType CN, items
    API->>DomainSvc: GetExchangeRate + GetTaxConfig
    DomainSvc->>DB: Query master data
    DB-->>DomainSvc: Rate và Config
    DomainSvc->>DomainSvc: Calculate pricing MAX KG-M3, VAT, ImportTax
    DomainSvc->>DB: INSERT Order with snapshot
    DomainSvc->>EventBus: OrderCreatedEvent
    API-->>Sales: 201 Created orderId, pricing

    Note over Sales,Notifier: PHASE 2 - Vận chuyển và Hoàn thành

    Sales->>API: PUT orders id complete sau khi giao hàng
    API->>DB: UPDATE Order Status Completed
    API->>EventBus: OrderChangeStatusEvent Completed

    EventBus->>InvoiceHandler: Handle event
    InvoiceHandler->>DB: Check Invoice exists
    DB-->>InvoiceHandler: Not exists
    InvoiceHandler->>DB: Pull Order Items Snapshot
    InvoiceHandler->>DB: INSERT Invoice và InvoiceLines
    InvoiceHandler->>EInvoiceSvc: SignAndSend invoice
    EInvoiceSvc-->>InvoiceHandler: MaCQT và SignedXml
    InvoiceHandler->>DB: UPDATE Invoice CQTCode
    InvoiceHandler->>Notifier: SendEmail customer invoice pdf
    Notifier->>Customer: Email hóa đơn

    Note over Sales,Notifier: PHASE 3 - Thanh toán

    Customer->>KeToan: Chuyển khoản và gửi UNC
    KeToan->>API: POST payments invoiceId amount
    API->>DB: INSERT PaymentTransaction
    API->>DomainSvc: RecalculateInvoiceStatus invoiceId
    DomainSvc->>DB: UPDATE Invoice AmountPaid và PaymentStatus
    DomainSvc->>EventBus: InvoicePaymentStatusChangedEvent

    EventBus->>Notifier: Notify Sales Paid
    Notifier->>Sales: Push notification

    Note over Sales,Notifier: PHASE 4 - Nếu quá hạn

    rect rgb(245, 166, 35)
        Note over EventBus,Notifier: Daily cron 8 AM
        EventBus->>DB: SELECT Invoice quá hạn chưa Paid
        DB-->>EventBus: List overdue
        EventBus->>DomainSvc: SetStatus Overdue
        EventBus->>Notifier: Email aging report
        Notifier->>Sales: Daily nhắc nợ
        Notifier->>KeToan: Daily nhắc nợ
    end
```

---

## 8. ERD — ENTITIES MỚI ĐỀ XUẤT

Sơ đồ thực thể (mới + tích hợp với entities hiện có).

```mermaid
erDiagram
    Order ||--o{ Invoice : "generates"
    Invoice ||--|{ InvoiceLine : "contains"
    Invoice ||--o{ PaymentTransaction : "receives"
    Invoice }o--|| Agency : "issued_for"
    Invoice }o--o| Batch : "aggregates"

    VehicleType ||--|{ VehicleCostStandard : "has_standards"

    VehicleCostStandard {
        Guid Id
        int VehicleTypeId FK
        enum ItemCode
        decimal Amount
        enum Currency
        enum Side
        date EffectiveFrom
        date EffectiveTo
    }

    ExchangeRate {
        int Id PK
        string FromCurrency
        string ToCurrency
        decimal Rate
        date EffectiveDate
        string Source
    }

    TaxRateConfig {
        int Id PK
        enum Kind
        decimal Rate
        string HsCodePrefix
        date EffectiveFrom
        date EffectiveTo
    }

    Invoice {
        Guid Id PK
        string InvoiceNumber UK
        Guid AgencyId FK
        Guid CustomerId FK
        Guid BatchId FK
        date IssueDate
        date DueDate
        enum Type
        decimal Subtotal
        decimal FreightCost
        decimal CustomsFee
        decimal ImportTax
        decimal Vat
        decimal Deposit
        decimal TotalAmount
        decimal AmountPaid
        enum PaymentStatus
        string CQTCode
        string SignedXmlPath
    }

    InvoiceLine {
        Guid Id PK
        Guid InvoiceId FK
        int Sequence
        string Description
        decimal Quantity
        decimal UnitPrice
        decimal LineTotal
        string HsCode
    }

    PaymentTransaction {
        Guid Id PK
        Guid InvoiceId FK
        enum Type
        decimal Amount
        string Method
        string ReferenceCode
        datetime TransactionDate
        string BankAccount
        string Note
    }

    BatchCostBreakdown {
        Guid Id PK
        Guid BatchId FK
        enum ItemCode
        decimal StandardAmount
        decimal ActualAmount
        decimal Variance
        string Note
    }

    Batch ||--o{ BatchCostBreakdown : "actual_costs"
    VehicleType }o--|| Batch : "vehicle_used"
```

---

## 9. STATE MACHINE — INVOICE LIFECYCLE

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Issued : Sign and Save
    Issued --> Sent : Gửi CQT thành công

    Sent --> Unpaid : Default
    Unpaid --> PartiallyPaid : Khách trả 1 phần
    PartiallyPaid --> Paid : Trả đủ
    Unpaid --> Paid : Trả đủ ngay
    Unpaid --> Overdue : DueDate quá
    PartiallyPaid --> Overdue : DueDate quá và thiếu
    Overdue --> Paid : Khách trả nốt
    Overdue --> BadDebt : Quá 60 ngày
    BadDebt --> Paid : Thu hồi muộn

    Sent --> Adjusted : Sai sót HĐ điều chỉnh
    Adjusted --> [*]

    Paid --> [*]

    note right of Adjusted
        Tạo Invoice mới Type=Adjustment
        Không xóa HĐ gốc
        Tuân thủ NĐ 123-2020-ND-CP
    end note

    note right of BadDebt
        Có thể trích lập dự phòng
        Quy định TT 48-2019-TT-BTC
    end note
```

---

## 10. ACTIVITY DIAGRAM — Cron Cảnh báo Công nợ

```mermaid
flowchart TD
    Start(["Cron Trigger 8:00 daily"]) --> Q1["Query Invoice WHERE PaymentStatus IN<br/>Unpaid, PartiallyPaid<br/>AND DueDate đã qua"]

    Q1 --> Count{"Count lớn hơn 0?"}
    Count -->|"0"| EndEmpty(["Skip và Log no overdue"])

    Count -->|"N rows"| Loop["For each Invoice"]
    Loop --> Calc["overdueDays = today trừ DueDate"]

    Calc --> Classify{"overdueDays?"}
    Classify -->|"dưới 30"| Bucket1["Bucket 1: 0-30 ngày"]
    Classify -->|"30 đến 60"| Bucket2["Bucket 2: 31-60"]
    Classify -->|"60 đến 90"| Bucket3["Bucket 3: 61-90"]
    Classify -->|"trên 90"| Bucket4["Bucket 4: trên 90"]

    Bucket4 --> AutoBadDebt["UPDATE PaymentStatus = BadDebt"]
    AutoBadDebt --> Buckets

    Bucket1 --> Buckets["Add to buckets"]
    Bucket2 --> Buckets
    Bucket3 --> Buckets

    Buckets --> NextRow{"More rows?"}
    NextRow -->|"Yes"| Loop
    NextRow -->|"No"| Aggregate["Aggregate by Agency và Customer"]

    Aggregate --> SendKT["Email Aging Report<br/>tổng cho Kế toán trưởng"]
    SendKT --> SendSales["Email từng Sales<br/>chỉ Invoice họ phụ trách"]
    SendSales --> SendCustomer{"Đã nhắc<br/>khách trên 3 lần?"}

    SendCustomer -->|"Chưa"| RemindCust["SMS và Email khách<br/>Increment ReminderCount"]
    SendCustomer -->|"Rồi"| SkipCust["Skip vì đã quá nhiều"]

    RemindCust --> Log
    SkipCust --> Log

    Log["Log execution và metrics:<br/>count, totalAmount"] --> EndNode(["Done"])

    style AutoBadDebt fill:#D0021B,color:#fff
    style SendKT fill:#4A90E2,color:#fff
    style RemindCust fill:#F5A623,color:#fff
```

---

## 11. DATA DICTIONARY (TÓM TẮT)

Các field key cần lưu ý — chi tiết xem ERD section 8.

| Entity | Field | Type | Note |
|---|---|---|---|
| `Order` | `ExchangeRateSnapshot` | decimal(18,4) | Bất biến sau create |
| `Order` | `VatRateSnapshot` | decimal(5,4) | 0.08 = 8% |
| `Invoice` | `InvoiceNumber` | varchar(20) | Unique, format `HĐ-yyyyMM-D5` |
| `Invoice` | `Subtotal` | decimal(18,2) | Tiền hàng (chưa thuế) |
| `Invoice` | `TotalAmount` | decimal(18,2) | Subtotal + Freight + UT + Inspection + ImportTax + VAT |
| `Invoice` | `PaymentStatus` | smallint | Enum 5 giá trị |
| `Invoice` | `CQTCode` | varchar(50) | Mã CQT trả về, nullable phase 1-2 |
| `PaymentTransaction` | `ReferenceCode` | varchar(50) | UNC, mã giao dịch ngân hàng |
| `VehicleCostStandard` | `ItemCode` | smallint | Enum 21 giá trị |
| `VehicleCostStandard` | `EffectiveFrom`/`To` | date | Versioning |

---

## 12. INTEGRATION POINTS

| # | Hệ thống ngoài | Direction | Protocol | Tần suất |
|---|---|---|---|---|
| INT-1 | Vietcombank Tỷ giá | IN | HTTPS GET | Daily 8:00 |
| INT-2 | Viettel/MISA e-Invoice | OUT | REST + XML | Real-time per invoice |
| INT-3 | VNPay/Momo (webhook) | IN | HTTPS POST callback | Per payment |
| INT-4 | Ngân hàng (sao kê) | IN | File upload (Excel/CSV) | Daily/Weekly |
| INT-5 | Email/SMS Gateway | OUT | SMTP / API | Real-time |
| INT-6 | Tổng cục Thuế | OUT (via provider) | XML chuẩn NĐ 123 | Real-time |

---

> **Cách render:** File này dùng Mermaid — render được trên:
> - GitHub/GitLab markdown viewer
> - VS Code (extension `Markdown Preview Mermaid Support`)
> - Obsidian (built-in)
> - Notion (paste Mermaid block)
>
> **Next:** Xem [USE-CASES-KE-TOAN.md](USE-CASES-KE-TOAN.md) để có spec chi tiết từng use case.
>
> **Blocker:** Trước khi implement → xem [WORKSHOP-QUESTIONS.md](WORKSHOP-QUESTIONS.md) (Q10, Q11 ảnh hưởng ERD §8).
