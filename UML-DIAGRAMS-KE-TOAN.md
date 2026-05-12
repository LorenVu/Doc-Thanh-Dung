# UML DIAGRAMS — Module Kế toán & Thuế CrossShip

> **Mã tài liệu:** UML-CS-ACCT-001 | **Phiên bản:** v1.0 | **Ngày:** 2026-05-12
> **Notation:** UML 2.5 — render bằng Mermaid (GitHub/VS Code/Obsidian compatible)
> **Related:** [BRD](BRD-KE-TOAN-THUE.md) · [Data Flow](DATA-FLOW-KE-TOAN.md) · [Use Cases](USE-CASES-KE-TOAN.md)

---

## MỤC LỤC

| # | Loại biểu đồ | Mục đích | Section |
|---|---|---|---|
| 1 | **Use Case Diagram** | Actor ↔ Use Case + relationships | [§1](#1-use-case-diagram) |
| 2 | **Sequence Diagram** | Trình tự tương tác per UC (7 cái) | [§2](#2-sequence-diagrams) |
| 3 | **Class Diagram** | Cấu trúc class UML đầy đủ | [§3](#3-class-diagram) |
| 4 | **Activity Diagram** | Workflow chi tiết (3 flow) | [§4](#4-activity-diagrams) |
| 5 | **State Machine Diagram** | Lifecycle Order + Payment | [§5](#5-state-machine-diagrams) |
| 6 | **Component Diagram** | Kiến trúc layer + module | [§6](#6-component-diagram) |
| 7 | **Deployment Diagram** | Hạ tầng production | [§7](#7-deployment-diagram) |
| 8 | **Package Diagram** | Tổ chức namespace .NET | [§8](#8-package-diagram) |

---

## 1. USE CASE DIAGRAM

Biểu đồ Use Case thể hiện **mối quan hệ giữa Actors và 10 Use Cases**, kèm các relationship `<<include>>`, `<<extend>>`.

```mermaid
graph TB
    %% Actors
    KTT(("Kế toán<br/>trưởng"))
    KT(("Kế toán<br/>viên"))
    Sales(("Sales<br/>CSKH"))
    Manager(("Manager<br/>đại lý"))
    GD(("Giám đốc"))
    KhoTQ(("Kho TQ"))
    KhoVN(("Kho VN"))
    Customer(("Khách<br/>hàng"))
    Cron(("System<br/>Cron"))
    EInv(("E-Invoice<br/>Provider"))

    %% Use Cases - Master Data
    UC01(["UC-01<br/>Quản lý<br/>định mức xe"])
    UC02(["UC-02<br/>Cập nhật<br/>tỷ giá"])
    UC03(["UC-03<br/>Cấu hình<br/>tỉ lệ thuế"])

    %% Use Cases - Transactional
    UC04(["UC-04<br/>Tạo Order<br/>tính giá auto"])
    UC05(["UC-05<br/>Sinh hóa đơn"])
    UC06(["UC-06<br/>Ghi nhận<br/>thanh toán"])
    UC10(["UC-10<br/>Hủy hoặc Điều chỉnh<br/>hóa đơn"])

    %% Use Cases - System/Report
    UC07(["UC-07<br/>Cảnh báo<br/>công nợ"])
    UC08(["UC-08<br/>Báo cáo PnL"])
    UC09(["UC-09<br/>Aging report"])

    %% Helper UC (include targets)
    UC_Calc(["include<br/>Tính cước<br/>MAX KG hoặc M3"])
    UC_Tax(["include<br/>Lookup thuế<br/>theo HsCode"])
    UC_Sign(["include<br/>Ký số và gửi<br/>CQT"])

    %% System boundary
    subgraph System["CROSSSHIP - Module Kế toán-Thuế"]
        UC01
        UC02
        UC03
        UC04
        UC05
        UC06
        UC07
        UC08
        UC09
        UC10
        UC_Calc
        UC_Tax
        UC_Sign
    end

    %% Actor-UC associations
    KTT --> UC01
    KTT --> UC03
    KTT --> UC09
    KTT -.->|"duyệt"| UC10
    KT --> UC02
    KT --> UC06
    KT --> UC10
    Sales --> UC04
    Manager --> UC08
    GD --> UC08
    Cron --> UC07
    Cron -.->|"trigger"| UC05
    KhoTQ -.->|"trigger"| UC04
    KhoVN -.->|"complete"| UC05
    Customer -.->|"thanh toán"| UC06
    EInv -.->|"callback"| UC05

    %% Include relationships
    UC04 -.->|"include"| UC_Calc
    UC04 -.->|"include"| UC_Tax
    UC05 -.->|"include"| UC_Sign
    UC10 -.->|"include"| UC_Sign

    %% Extend relationships
    UC07 -.->|"extend quá hạn 60d"| UC10
    UC04 -.->|"extend FullTruck"| UC05

    style System fill:#E8F4F8,stroke:#4A90E2,stroke-width:2px
    style UC01 fill:#FFE5B4
    style UC02 fill:#FFE5B4
    style UC03 fill:#FFE5B4
    style UC04 fill:#B4E7CE
    style UC05 fill:#B4E7CE
    style UC06 fill:#B4E7CE
    style UC07 fill:#FFB4B4
    style UC08 fill:#D4B4E7
    style UC09 fill:#D4B4E7
    style UC10 fill:#B4E7CE
    style UC_Calc fill:#F0F0F0
    style UC_Tax fill:#F0F0F0
    style UC_Sign fill:#F0F0F0
```

### Bảng giải thích relationships

| Loại | Ý nghĩa | Ví dụ trong sơ đồ |
|---|---|---|
| **Association** (—→) | Actor trực tiếp tương tác UC | Sales → UC-04 |
| **Trigger** (-.->) | Actor không tương tác trực tiếp, chỉ trigger | Cron → UC-07 |
| **«include»** | UC mẹ luôn gọi UC con | UC-04 include "Tính cước MAX" |
| **«extend»** | UC con chỉ thực thi khi điều kiện thỏa | UC-07 extend UC-10 khi quá 60 ngày |

### Phân nhóm Use Case theo màu

- 🟠 **Cam** — Master Data (UC-01, 02, 03)
- 🟢 **Xanh** — Transactional (UC-04, 05, 06, 10)
- 🔴 **Đỏ** — System background (UC-07)
- 🟣 **Tím** — Reporting (UC-08, 09)
- ⚪ **Xám đứt** — Helper UC (include target)

---

## 2. SEQUENCE DIAGRAMS

Sequence Diagram **per Use Case** thể hiện chi tiết tương tác giữa các thành phần.

### 2.1. Sequence — UC-04: Tạo Order với pricing tự động

```mermaid
sequenceDiagram
    autonumber
    actor Sales
    participant API
    participant CmdHandler
    participant FreightSvc
    participant TaxSvc
    participant ERRepo
    participant TRRepo
    participant AgencyRepo
    participant OrderRepo
    participant EventBus

    Sales->>API: POST orders transportType CN, items, hsCode, agencyId
    API->>API: Validate DTO và Authorize
    API->>CmdHandler: Send CreateOrderCommand

    CmdHandler->>AgencyRepo: GetById agencyId
    AgencyRepo-->>CmdHandler: Agency và TransportPricing

    CmdHandler->>ERRepo: GetRateAtDate today CNY VND
    ERRepo-->>CmdHandler: ExchangeRate Rate 3920

    CmdHandler->>TRRepo: GetRates date hsCode
    TRRepo-->>CmdHandler: Vat 0.08 ImportTax 0.20 TrustFee 0.01

    CmdHandler->>FreightSvc: Calculate items pricing
    Note over FreightSvc: Apply BR-03 MAX KG pkg M3 pblock
    FreightSvc-->>CmdHandler: FreightCost 67.620.000

    CmdHandler->>TaxSvc: CalculateTaxes subtotal freight rates
    Note over TaxSvc: Subtotal x Rate cho UT NK VAT trên CIF
    TaxSvc-->>CmdHandler: TrustFee ImportTax Vat

    CmdHandler->>CmdHandler: Compose Order với Snapshots

    CmdHandler->>OrderRepo: Add order
    OrderRepo-->>CmdHandler: orderId

    CmdHandler->>EventBus: Publish OrderCreatedEvent
    CmdHandler-->>API: OrderDto id pricingBreakdown
    API-->>Sales: 201 Created
```

---

### 2.2. Sequence — UC-05: Sinh hóa đơn (event-driven)

```mermaid
sequenceDiagram
    autonumber
    participant Order
    participant EventBus
    participant Handler
    participant InvRepo
    participant OrderRepo
    participant InvNumGen
    participant EInvSvc
    participant PdfSvc
    participant Mailer

    Order->>EventBus: Publish OrderChangeStatusEvent Status Completed
    EventBus->>Handler: Dispatch

    Handler->>InvRepo: ExistsByOrderId orderId
    InvRepo-->>Handler: false

    Handler->>OrderRepo: GetByIdWithItems orderId
    OrderRepo-->>Handler: Order Items Snapshot

    alt CustomerSegment FullTruck
        Handler->>OrderRepo: GetUninvoicedByBatch batchId
        OrderRepo-->>Handler: List Orders
        Note over Handler: Aggregate amounts
    end

    Handler->>InvNumGen: GenerateNext month 202605
    InvNumGen-->>Handler: HĐ-202605-00198

    Handler->>Handler: Compose Invoice và InvoiceLines từ snapshot
    Handler->>InvRepo: Add invoice

    par E-Invoice signing Phase 4
        Handler->>EInvSvc: SignAndSend invoice
        EInvSvc->>EInvSvc: XML signing và send CQT
        EInvSvc-->>Handler: CQTCode SignedXmlPath
        Handler->>InvRepo: UpdateCqtInfo invoiceId cqtCode
    and PDF rendering
        Handler->>PdfSvc: Render invoiceTemplate invoice
        PdfSvc-->>Handler: pdfBytes
    end

    Handler->>Mailer: SendInvoice customer email pdf xml
    Mailer-->>Handler: messageId

    Handler->>EventBus: Publish InvoiceIssuedEvent
```

---

### 2.3. Sequence — UC-06: Ghi nhận thanh toán

```mermaid
sequenceDiagram
    autonumber
    actor KT
    participant API
    participant CmdHandler
    participant InvRepo
    participant PayRepo
    participant StatusSvc
    participant EventBus

    KT->>API: POST payments invoiceId amount refCode method

    API->>CmdHandler: Send RecordPaymentCommand

    CmdHandler->>InvRepo: GetById invoiceId
    InvRepo-->>CmdHandler: Invoice

    alt Invoice Status đã Paid
        CmdHandler-->>API: 400 Already paid
        API-->>KT: Error
    end

    CmdHandler->>PayRepo: ExistsByRefCode refCode
    PayRepo-->>CmdHandler: false
    Note over PayRepo: Idempotency check

    CmdHandler->>CmdHandler: Create PaymentTransaction
    CmdHandler->>PayRepo: Add payment

    CmdHandler->>PayRepo: SumByInvoiceId invoiceId
    PayRepo-->>CmdHandler: totalPaid 11.028.392

    CmdHandler->>StatusSvc: Calculate invoice totalPaid
    Note over StatusSvc: totalPaid lớn hơn TotalAmount thì Paid
    StatusSvc-->>CmdHandler: PaymentStatus Paid

    CmdHandler->>InvRepo: Update invoice AmountPaid Status

    CmdHandler->>EventBus: Publish InvoicePaymentStatusChangedEvent
    CmdHandler-->>API: PaymentDto
    API-->>KT: 201 Created
```

---

### 2.4. Sequence — UC-07: Cron Cảnh báo công nợ

```mermaid
sequenceDiagram
    autonumber
    participant Scheduler
    participant Job
    participant InvRepo
    participant Calc
    participant Mailer
    participant SmsSvc
    actor KTT
    actor Sales
    actor Cust

    Scheduler->>Job: Trigger at 08:00 daily
    Job->>InvRepo: GetOverdueInvoices asOf today
    InvRepo-->>Job: List Invoices N records

    alt N bằng 0
        Job->>Job: Log No overdue
    else N lớn hơn 0
        loop foreach invoice
            Job->>Calc: ComputeOverdueDays invoice
            Calc-->>Job: days

            alt days lớn hơn 60
                Job->>InvRepo: SetStatus invoice BadDebt
            else days từ 30 đến 60
                Job->>InvRepo: SetStatus invoice Overdue
            end
        end

        Job->>Calc: GroupByCustomer Agency Aging buckets
        Calc-->>Job: AgingReport

        par Email KTT
            Job->>Mailer: SendAggregatedReport KTT email
            Mailer-->>KTT: Aging report
        and Email per Sales
            Job->>Mailer: SendPerSales sales email
            Mailer-->>Sales: Sales specific list
        and Customer reminders nếu ReminderCount dưới 3
            Job->>Mailer: SendCustomerReminder
            Mailer-->>Cust: Nhắc nợ
            Job->>SmsSvc: SendSms customer phone
            SmsSvc-->>Cust: SMS
            Job->>InvRepo: IncrementReminderCount invoiceId
        end
    end

    Job->>Job: Log metrics count totalAmount duration
```

---

### 2.5. Sequence — UC-08: Báo cáo P&L 1 xe

```mermaid
sequenceDiagram
    autonumber
    actor Manager
    participant API
    participant Handler
    participant Cache
    participant InvRepo
    participant VCSRepo
    participant BCBRepo
    participant BatchRepo

    Manager->>API: GET reports batch-pnl batchId X

    API->>Handler: Send GetBatchProfitQuery
    Handler->>Cache: Get pnl X

    alt Cache hit dưới 5 phút
        Cache-->>Handler: cached report
    else Cache miss
        Handler->>BatchRepo: GetById batchId
        BatchRepo-->>Handler: Batch VehicleTypeId

        par Revenue query
            Handler->>InvRepo: SumByBatchId batchId
            InvRepo-->>Handler: revenue 301.473.360
        and Standard cost
            Handler->>VCSRepo: GetByVehicleType vehicleTypeId asOfDate
            VCSRepo-->>Handler: 21 cost lines
            Handler->>Handler: Σ Amount 20.740.000
        and Actual cost
            Handler->>BCBRepo: GetByBatchId batchId
            BCBRepo-->>Handler: BatchCostBreakdown
            Handler->>Handler: Σ ActualAmount 185.008.000
        end

        Handler->>Handler: Compute GrossProfit NetProfit Variance Margin
        Handler->>Cache: Set pnl X report TTL 5min
    end

    Handler-->>API: BatchProfitDto
    API-->>Manager: 200 OK Excel PDF link
```

---

### 2.6. Sequence — UC-10: Hủy/Điều chỉnh hóa đơn

```mermaid
sequenceDiagram
    autonumber
    actor KT
    actor KTT
    participant API
    participant Handler
    participant Approval
    participant InvRepo
    participant EInvSvc
    participant EventBus

    KT->>API: POST invoices id adjust reason type deltaAmount
    API->>Handler: Send AdjustInvoiceCommand

    Handler->>InvRepo: GetById originalId
    InvRepo-->>Handler: Invoice Status Sent hoặc Paid

    alt Status Adjusted
        Handler-->>API: 400 Already adjusted
    end

    Handler->>Approval: RequestApproval KTT AdjustInvoice payload
    Note over Approval: Pending approval workflow
    Approval-->>KTT: Email Notification
    KTT->>Approval: Approve
    Approval-->>Handler: ApprovedEvent

    Handler->>Handler: Create new Invoice Type Adjustment
    Handler->>InvRepo: Add adjustmentInvoice
    Handler->>InvRepo: SetStatus original Adjusted

    Handler->>EInvSvc: SignAndSendAdjustment invoice
    EInvSvc-->>Handler: CQTCode

    Handler->>EventBus: Publish InvoiceAdjustedEvent
    Handler-->>API: AdjustmentDto
    API-->>KT: 201 Created
```

---

### 2.7. Sequence — UC-01: Quản lý định mức xe (CRUD master)

```mermaid
sequenceDiagram
    autonumber
    actor KTT
    participant API
    participant Handler
    participant Repo
    participant Audit
    participant Cache

    KTT->>API: PUT master vehicle-cost-standards id amount effectiveFrom

    API->>Handler: Send UpdateCostCommand
    Handler->>Repo: GetActiveByKey vehicleTypeId itemCode
    Repo-->>Handler: Current standard

    alt effectiveFrom trước today
        Handler-->>API: 400 Cannot backdate
    end

    Handler->>Repo: Close old record EffectiveTo
    Handler->>Repo: Insert new record EffectiveFrom

    Handler->>Audit: LogChange userId before after
    Handler->>Cache: Invalidate cost-std

    Handler-->>API: VehicleCostStdDto
    API-->>KTT: 200 OK
```

---

## 3. CLASS DIAGRAM

UML Class Diagram với attributes, methods, relationships.

```mermaid
classDiagram
    direction LR

    %% Aggregate roots (existing)
    class Order {
        +Guid Id
        +string OrderNumber
        +string TrackingNumber
        +TransportType TransportType
        +decimal PricePerKg
        +decimal PricePerBlock
        +AdditionalPrice AdditionalPrice
        +decimal TotalCost
        +decimal ExchangeRateSnapshot
        +decimal VatRateSnapshot
        +decimal ImportTaxRateSnapshot
        +CustomerSegment Segment
        +OrderStatus Status
        +Guid AgencyId
        +Guid PackageId
        +Calculate() void
        +SetStatus(OrderStatus) void
    }

    class Invoice {
        +Guid Id
        +string InvoiceNumber
        +Guid AgencyId
        +Guid BatchId
        +InvoiceType Type
        +decimal Subtotal
        +decimal FreightCost
        +decimal CustomsFee
        +decimal ImportTax
        +decimal Vat
        +decimal Deposit
        +decimal TotalAmount
        +decimal AmountPaid
        +PaymentStatus PaymentStatus
        +DateOnly IssueDate
        +DateOnly DueDate
        +string CQTCode
        +int ReminderCount
        +RecordPayment(amount) void
        +Adjust(reason) Invoice
        +RecalculateStatus() void
    }

    class InvoiceLine {
        +Guid Id
        +Guid InvoiceId
        +int Sequence
        +string Description
        +decimal Quantity
        +decimal UnitPrice
        +decimal LineTotal
        +string HsCode
    }

    class PaymentTransaction {
        +Guid Id
        +Guid InvoiceId
        +PaymentType Type
        +decimal Amount
        +string Method
        +string ReferenceCode
        +DateTime TransactionDate
        +string BankAccount
    }

    %% Master data ─────────────────────────────
    class VehicleCostStandard {
        +Guid Id
        +int VehicleTypeId
        +CostItemCode ItemCode
        +decimal Amount
        +CurrencyCode Currency
        +CostSide Side
        +DateOnly EffectiveFrom
        +DateOnly EffectiveTo
        +IsActive(date) bool
    }

    class ExchangeRate {
        +int Id
        +string FromCurrency
        +string ToCurrency
        +decimal Rate
        +DateOnly EffectiveDate
        +string Source
    }

    class TaxRateConfig {
        +int Id
        +TaxKind Kind
        +decimal Rate
        +string HsCodePrefix
        +DateOnly EffectiveFrom
        +DateOnly EffectiveTo
        +Matches(hsCode, date) bool
    }

    class BatchCostBreakdown {
        +Guid Id
        +Guid BatchId
        +CostItemCode ItemCode
        +decimal StandardAmount
        +decimal ActualAmount
        +decimal Variance
    }

    %% Existing entities (compact) ─────────────
    class VehicleType {
        +int Id
        +string Name
        +decimal BasePrice
        +decimal PricePerKg
        +decimal PricePerVolume
    }

    class Agency {
        +Guid Id
        +string Code
        +TransportPricing Pricing
    }

    class Batch {
        +Guid Id
        +string BatchNumber
        +BatchStatus Status
        +int WarehouseId
    }

    class OrderItem {
        +Guid Id
        +Guid OrderId
        +string ItemCode
        +int Quantity
        +decimal UnitPrice
    }

    %% Enums ────────────────────────────────────
    class PaymentStatus {
        <<enumeration>>
        Unpaid
        PartiallyPaid
        Paid
        Overdue
        BadDebt
    }

    class InvoiceType {
        <<enumeration>>
        Retail
        Wholesale
        FullTruck
        Adjustment
        Replacement
    }

    class CostItemCode {
        <<enumeration>>
        KiemDichYTe
        HaiQuanB1
        BienPhong
        TiepNhan
        PhiHaTang
        PhiSangTai
        TachHS
        HQGiamSat
        LuuCaTQ
        LuuCaVN
        VeBaiVN
        VeBaiTQ
        CongNhan
        BoiDuongCN
        InBienLai
        KiemDichTQ
        RaMuonHQ
        CoiBatTQ
        RaMuonBP
        TemXeTQ
    }

    class TaxKind {
        <<enumeration>>
        VAT
        ImportTax
        TrustFee
    }

    class CustomerSegment {
        <<enumeration>>
        Retail
        Lot
        MixedLoad
        FullTruck
    }

    %% Relationships ────────────────────────────
    Order "1" *-- "0..*" OrderItem : contains
    Order "0..*" --> "1" Agency : belongs
    Order "0..*" --> "0..1" Batch : assigned to
    Order ..> CustomerSegment : uses

    Invoice "1" *-- "1..*" InvoiceLine : has lines
    Invoice "1" o-- "0..*" PaymentTransaction : receives
    Invoice "0..*" --> "1" Agency : issued to
    Invoice "0..*" --> "0..1" Batch : aggregates
    Invoice "0..*" ..> "0..1" Invoice : adjusts
    Invoice ..> PaymentStatus : uses
    Invoice ..> InvoiceType : uses

    Order "1" --> "1..*" Invoice : generates

    VehicleType "1" *-- "0..21" VehicleCostStandard : has standards
    VehicleCostStandard ..> CostItemCode : uses
    VehicleCostStandard "0..*" --> "0..1" VehicleType

    Batch "1" *-- "0..21" BatchCostBreakdown : actual costs
    BatchCostBreakdown ..> CostItemCode : uses

    TaxRateConfig ..> TaxKind : uses
```

### Class Stereotypes

| Stereotype | Mô tả |
|---|---|
| `«AggregateRoot»` | Order, Invoice, Batch, Agency — entry point của aggregate |
| `«Entity»` | InvoiceLine, OrderItem, PaymentTransaction — entity bên trong aggregate |
| `«ValueObject»` | AdditionalPrice, Dimension, Address |
| `«Enum»` | PaymentStatus, InvoiceType, CostItemCode, TaxKind |
| `«Service»` (Application) | InvoiceGeneratorHandler, FreightCalculator |

### Cardinality notation
- `1`, `0..1`, `0..*`, `1..*` — multiplicity
- `*--` composition (lifecycle phụ thuộc)
- `o--` aggregation (lifecycle độc lập)
- `..>` dependency
- `-->` association

---

## 4. ACTIVITY DIAGRAMS

### 4.1. Activity — Workflow phê duyệt HĐ điều chỉnh (UC-10)

```mermaid
flowchart TD
    Start(["KT phát hiện sai sót"]) --> Fill["Điền form điều chỉnh:<br/>Loại Decrease, Increase, Replace<br/>Lý do, Số tiền delta"]

    Fill --> Submit["Submit request"]
    Submit --> Validate{"Validate input?"}

    Validate -->|"Fail"| ShowError["Hiển thị lỗi inline"]
    ShowError --> Fill

    Validate -->|"Pass"| CheckAmount{"Số tiền điều chỉnh<br/>dưới 5 triệu?"}

    CheckAmount -->|"Yes"| AutoApprove["Auto-approve<br/>vì dưới ngưỡng"]
    CheckAmount -->|"No"| NotifyKTT["Notify KTT để duyệt"]

    NotifyKTT --> WaitKTT{"KTT response?"}
    WaitKTT -->|"24h timeout"| Escalate["Escalate to CFO"]
    WaitKTT -->|"Approve"| CreateAdj["Tạo Invoice Type Adjustment"]
    WaitKTT -->|"Reject"| LogReject["Log và Notify KT"]

    Escalate --> CFOReview{"CFO response?"}
    CFOReview -->|"Approve"| CreateAdj
    CFOReview -->|"Reject"| LogReject

    AutoApprove --> CreateAdj

    CreateAdj --> CloseOriginal["Close Invoice gốc<br/>Status = Adjusted"]
    CloseOriginal --> SendCQT["Gửi HĐ điều chỉnh<br/>lên CQT dưới 48h"]

    SendCQT --> CQTResp{"CQT response?"}
    CQTResp -->|"Accept"| Done(["Hoàn thành"])
    CQTResp -->|"Reject"| FixAndRetry["Sửa và Retry"]
    FixAndRetry --> SendCQT

    LogReject --> Notified(["KT nhận thông báo"])

    style AutoApprove fill:#B4E7CE
    style NotifyKTT fill:#FFE5B4
    style Escalate fill:#FFB4B4
    style Done fill:#B4E7CE
    style Notified fill:#FFB4B4
```

### 4.2. Activity — Tính giá Order (UC-04 chi tiết)

```mermaid
flowchart TD
    Start(["Receive CreateOrderCommand"]) --> Validate{"Validate<br/>request?"}

    Validate -->|"Fail"| Reject(["400 Bad Request"])
    Validate -->|"Pass"| LoadAgency["Load Agency và TransportPricing"]

    LoadAgency --> Branch{"TransportType?"}

    Branch -->|"Ecommerce hoặc Tiểu ngạch"| SimpleCalc["Simple flow"]
    Branch -->|"CN hoặc TMĐT-VAT"| ComplexCalc["Complex flow"]

    SimpleCalc --> S1["Get PricePerKg và Block từ Agency"]
    S1 --> S2["Freight = MAX KG M3"]
    S2 --> S3["VAT = Freight x 8 phần trăm"]
    S3 --> ComposeOrder

    ComplexCalc --> C1{"HS Code provided?"}
    C1 -->|"No"| RejectHS(["400 HS Code required"])
    C1 -->|"Yes"| C2["Get ExchangeRate today"]

    C2 --> C2a{"Rate exists?"}
    C2a -->|"No"| RejectER(["400 No rate today"])
    C2a -->|"Yes"| C3["Get TaxRates by HsCode và date"]

    C3 --> C4["Compute Subtotal = Qty x Price x Rate"]
    C4 --> C5["Compute Freight MAX KG M3"]
    C5 --> C6["Compute TrustFee 1 phần trăm"]
    C6 --> C7["Compute ImportTax by HsCode rate"]
    C7 --> C8["Compute VAT on full CIF và tax"]
    C8 --> C9["Total = Σ trừ Deposit"]
    C9 --> ComposeOrder

    ComposeOrder["Compose Order entity và Snapshots"] --> Persist["OrderRepo Add"]
    Persist --> Emit["Publish OrderCreatedEvent"]
    Emit --> Return(["201 Created và Pricing"])

    style ComplexCalc fill:#FFE5B4
    style SimpleCalc fill:#B4E7CE
    style Return fill:#B4E7CE
    style Reject fill:#FFB4B4
    style RejectHS fill:#FFB4B4
    style RejectER fill:#FFB4B4
```

### 4.3. Activity — Quy trình end-to-end vận chuyển + kế toán

```mermaid
flowchart LR
    A(["Sales tạo Order"]) --> B["Nhập kho TQ"]
    B --> C["Xếp xe TQ tạo Batch"]
    C --> D["Vận chuyển sang VN"]
    D --> E["Báo quan"]
    E --> F["Kiểm hóa"]
    F --> G["Thông quan"]
    G --> H["Nhập kho VN"]
    H --> I["Xếp chuyến giao"]
    I --> J["Giao hàng POD"]
    J --> K["Order = Completed"]
    K --> L["Auto sinh Invoice"]
    L --> M{"Có e-Invoice<br/>provider?"}
    M -->|"Yes"| N["Ký số và Gửi CQT"]
    M -->|"No"| O["PDF nội bộ"]
    N --> P["Gửi mail Customer"]
    O --> P
    P --> Q["Chờ thanh toán"]
    Q --> R{"Đến hạn?"}
    R -->|"Chưa"| S["Theo dõi"]
    R -->|"Quá hạn"| T["Cron cảnh báo"]
    T --> U{"Quá 60d?"}
    U -->|"Yes"| V["BadDebt"]
    U -->|"No"| W["Overdue và nhắc"]
    Q --> X["Khách trả"]
    X --> Y["Ghi nhận Payment"]
    Y --> Z["Status = Paid"]
    Z --> EndNode(["Hoàn tất chu trình"])

    style L fill:#FFE5B4
    style T fill:#FFB4B4
    style V fill:#D0021B,color:#fff
    style EndNode fill:#B4E7CE
```

---

## 5. STATE MACHINE DIAGRAMS

### 5.1. State — Order Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Created : Sales tạo order

    Created --> LabelGenerated : Sinh nhãn VC
    Created --> ImportedWarehouse : Nhập kho TQ

    LabelGenerated --> ImportedWarehouse
    ImportedWarehouse --> PackedInBox : Xếp thùng
    PackedInBox --> LeftChinaWarehouse : Xuất kho TQ
    LeftChinaWarehouse --> Batched : Xếp lô

    Batched --> CustomsDeclaration : Báo quan
    CustomsDeclaration --> UnderInspection : Kiểm hóa
    UnderInspection --> CustomsCleared : Thông quan

    CustomsCleared --> ImportVnWarehouse : Nhập kho VN
    ImportVnWarehouse --> LeftWarehouse : Xuất kho VN
    LeftWarehouse --> Completed : Giao thành công + POD

    Completed --> [*] : Trigger sinh Invoice

    note right of Completed
        Emit OrderChangeStatusEvent
        Handler tạo Invoice UC-05
    end note
```

### 5.2. State — Invoice Lifecycle (đầy đủ)

```mermaid
stateDiagram-v2
    [*] --> Draft : Tạo từ OrderCompleted

    Draft --> Issued : Validate OK + Save
    Issued --> Sent : Gửi CQT thành công

    state Receivable {
        [*] --> Unpaid
        Unpaid --> PartiallyPaid : Trả 1 phần
        PartiallyPaid --> Paid : Trả đủ
        Unpaid --> Paid : Trả 1 lần đủ

        Unpaid --> Overdue : DueDate đã qua
        PartiallyPaid --> Overdue
        Overdue --> Paid : Trả nốt
        Overdue --> BadDebt : Quá 60 ngày
        BadDebt --> Paid : Thu hồi muộn
        Paid --> [*]
    }

    Sent --> Receivable

    Sent --> Adjusted : Sai sót HĐ điều chỉnh
    Sent --> Replaced : Thay thế toàn bộ

    Adjusted --> [*]
    Replaced --> [*]

    note right of Adjusted
        Tạo new Invoice
        Type = Adjustment
        OriginalInvoiceId X
        Theo NĐ 123-2020
    end note

    note left of BadDebt
        Trích lập dự phòng
        TT 48-2019-TT-BTC
    end note
```

### 5.3. State — PaymentTransaction (append-only)

```mermaid
stateDiagram-v2
    [*] --> Pending : POST payments
    Pending --> Confirmed : Validate và Save
    Confirmed --> [*]

    Pending --> Failed : Validation error
    Failed --> [*]

    note right of Confirmed
        Append-only không update
        Sai thì tạo Refund mới
    end note
```

---

## 6. COMPONENT DIAGRAM

Kiến trúc Clean Architecture + DDD của module Kế toán.

```mermaid
graph TB
    subgraph Presentation["Presentation Layer - OrderManagement API"]
        Ctrl1["OrdersController"]
        Ctrl2["InvoicesController"]
        Ctrl3["PaymentsController"]
        Ctrl4["ReportsController"]
        Ctrl5["MasterDataController"]
        SwaggerUI["Swagger UI"]
        Auth["JWT Auth Middleware"]
    end

    subgraph Application["Application Layer - Features"]
        OrderCmd["Orders Commands<br/>CreateOrder, UpdateOrder"]
        InvCmd["Invoices Commands<br/>GenerateInvoice, AdjustInvoice"]
        PayCmd["Payments Commands<br/>RecordPayment"]
        RepQry["Reports Queries<br/>GetBatchPnL, GetAging"]
        MDCmd["MasterData Commands<br/>UpdateCostStd, UpdateRate"]

        EventHandlers["Event Handlers<br/>InvoiceGenerator, StatusUpdater"]

        AppSvc["Application Services<br/>FreightCalculator<br/>TaxCalculator<br/>InvoiceNumberGen<br/>AgingCalculator"]
    end

    subgraph Domain["Domain Layer - Entities và ValueObjects"]
        Aggr["Aggregates:<br/>Order, Invoice, Batch,<br/>Agency, VehicleCostStandard"]
        VO["Value Objects:<br/>AdditionalPrice, Dimension,<br/>ExchangeRateSnapshot"]
        DE["Domain Events:<br/>OrderCreated, InvoiceIssued,<br/>PaymentRecorded"]
        DomSvc["Domain Services:<br/>InvoiceStatusCalculator"]
    end

    subgraph Infrastructure["Infrastructure Layer"]
        EF["EF Core DbContext"]
        Repos["Repositories:<br/>IOrderRepo, IInvoiceRepo,<br/>IExchangeRateRepo, IPayRepo"]

        Cron["Hangfire Scheduler<br/>OverdueAlertJob"]
        Outbox["Outbox Pattern"]
        Cache["Memory Cache"]

        EInvAdp["E-Invoice Adapter<br/>Viettel hoặc MISA SDK"]
        EmailAdp["Email Adapter<br/>SendGrid hoặc SMTP"]
        SmsAdp["SMS Adapter"]
        VcbAdp["Vietcombank API Adapter"]
    end

    subgraph External["External Systems"]
        PG[("PostgreSQL")]
        Redis[("Redis Cache")]
        SMTP["SMTP Server"]
        EInvProvider["E-Invoice Provider"]
        Vcb["Vietcombank API"]
    end

    Ctrl1 --> OrderCmd
    Ctrl2 --> InvCmd
    Ctrl3 --> PayCmd
    Ctrl4 --> RepQry
    Ctrl5 --> MDCmd
    Ctrl1 -.-> Auth

    OrderCmd --> Aggr
    InvCmd --> Aggr
    PayCmd --> Aggr
    RepQry --> Repos
    MDCmd --> Aggr

    OrderCmd --> AppSvc
    InvCmd --> AppSvc

    Aggr --> DE
    DE --> EventHandlers
    EventHandlers --> InvCmd

    Aggr --> DomSvc

    OrderCmd --> Repos
    Repos --> EF
    EF --> PG

    Cron --> InvCmd
    Cron --> RepQry

    EventHandlers --> Outbox
    Outbox --> EInvAdp
    Outbox --> EmailAdp

    EInvAdp --> EInvProvider
    EmailAdp --> SMTP
    SmsAdp -.-> SMTP
    VcbAdp --> Vcb

    AppSvc --> Cache
    Cache --> Redis

    style Presentation fill:#E3F2FD
    style Application fill:#FFF3E0
    style Domain fill:#F3E5F5
    style Infrastructure fill:#E8F5E9
    style External fill:#FFEBEE
```

### Dependency rules (Clean Architecture)
```
Presentation → Application → Domain ← Infrastructure
                                ↑
                            (Domain không phụ thuộc bất kỳ layer nào)
```

---

## 7. DEPLOYMENT DIAGRAM

Hạ tầng production proposal.

```mermaid
graph TB
    subgraph Internet["Internet"]
        Browser["Browser - Sales và KT"]
        MobileApp["Mobile App - Manager"]
        Customer["Customer Portal"]
    end

    subgraph CDN["Cloudflare CDN"]
        WAF["WAF và DDoS protection"]
        StaticAssets["Static Assets"]
    end

    subgraph DC["Data Center Cloud Azure hoặc AWS"]
        subgraph LB["Load Balancer"]
            ALB["Application Load Balancer"]
        end

        subgraph WebTier["Web Tier - Auto Scaling"]
            API1["API Instance 1<br/>OrderManagement API<br/>4 vCPU 8GB"]
            API2["API Instance 2"]
            API3["API Instance N"]
        end

        subgraph BgTier["Background Tier"]
            HangFire["Hangfire Worker<br/>OverdueJob<br/>2 vCPU 4GB"]
            Outbox["Outbox Processor"]
        end

        subgraph DataTier["Data Tier"]
            PGPrimary[("PostgreSQL Primary<br/>16 vCPU 64GB 500GB SSD")]
            PGReplica[("PostgreSQL Replica<br/>Read-only")]
            RedisCluster[("Redis Cluster<br/>Cache và Sessions")]
            BlobStorage[("Blob Storage<br/>PDF và XML hóa đơn")]
        end
    end

    subgraph SaaS["Third-party SaaS"]
        EInvSaaS["E-Invoice Provider<br/>Viettel SInvoice"]
        SendGrid["SendGrid Email"]
        Twilio["Twilio SMS"]
        VcbApi["Vietcombank Open API"]
    end

    Browser --> WAF
    MobileApp --> WAF
    Customer --> WAF

    WAF --> ALB
    StaticAssets -.-> Browser

    ALB --> API1
    ALB --> API2
    ALB --> API3

    API1 --> PGPrimary
    API2 --> PGPrimary
    API3 --> PGPrimary
    API1 -.->|"read-only"| PGReplica
    API2 -.->|"read-only"| PGReplica
    API3 -.->|"read-only"| PGReplica
    API1 --> RedisCluster
    API2 --> RedisCluster
    API3 --> RedisCluster
    API1 --> BlobStorage
    API2 --> BlobStorage
    API3 --> BlobStorage

    HangFire --> PGPrimary
    HangFire --> RedisCluster
    Outbox --> PGPrimary

    API1 -->|"HTTPS"| EInvSaaS
    API2 -->|"HTTPS"| EInvSaaS
    API3 -->|"HTTPS"| EInvSaaS
    API1 -->|"HTTPS"| SendGrid
    HangFire -->|"HTTPS"| SendGrid
    HangFire -->|"HTTPS"| Twilio
    HangFire -->|"HTTPS daily"| VcbApi

    EInvSaaS -->|"webhook callback"| ALB

    style WAF fill:#FFB4B4
    style PGPrimary fill:#4A90E2,color:#fff
    style EInvSaaS fill:#9013FE,color:#fff
```

### Specs khuyến nghị (mid-scale: 10K Invoice/tháng)
| Component | Spec | Note |
|---|---|---|
| API instance | 4 vCPU / 8GB RAM | Auto-scale 2-6 instances |
| Hangfire | 2 vCPU / 4GB | 1 instance đủ |
| PostgreSQL Primary | 16 vCPU / 64GB / 500GB SSD | RDS hoặc managed |
| PG Replica | Same | Read-only cho báo cáo |
| Redis | 2GB | Session + cache |
| Blob | S3-compatible | 10 năm retention |

---

## 8. PACKAGE DIAGRAM

Tổ chức namespace của module Kế toán trong .NET.

```mermaid
graph TB
    subgraph CoreDomain["OrderManagement Domain"]
        DEnt["Entities<br/>Order, Invoice, Payment<br/>VehicleCostStandard<br/>ExchangeRate, TaxRateConfig"]
        DEnum["Enums<br/>PaymentStatus, InvoiceType<br/>CostItemCode, TaxKind, CurrencyCode"]
        DVO["ValueObjects<br/>AdditionalPrice<br/>ExchangeRateSnapshot"]
        DEvent["DomainEvents Invoices<br/>InvoiceIssuedEvent<br/>PaymentStatusChangedEvent"]
        DCommon["Common<br/>AuditedAggregateRoot<br/>BaseEntity"]
    end

    subgraph CoreApp["OrderManagement Application"]
        AFeat["Features<br/>Invoices Commands<br/>Invoices Queries<br/>Payments, Reports, MasterData"]
        ASvc["Services<br/>FreightCalculator<br/>TaxCalculator<br/>InvoiceNumberGenerator<br/>AgingCalculator"]
        AContract["Contracts Interfaces<br/>IInvoiceRepo<br/>IPaymentRepo<br/>IExchangeRateRepo<br/>ITaxRateRepo"]
        AHandler["EventHandlers<br/>InvoiceGeneratorHandler"]
    end

    subgraph CoreInfra["OrderManagement Infrastructure"]
        IPersist["Persistence<br/>Configurations<br/>Repositories<br/>Migrations, Seed"]
        IExt["ExternalServices<br/>EInvoiceProvider<br/>EmailService, SmsService<br/>VietcombankClient"]
        IJobs["BackgroundJobs<br/>OverdueAlertJob<br/>ExchangeRateFetchJob"]
    end

    subgraph CoreAPI["OrderManagement API"]
        Endpts["Endpoints<br/>Invoices, Payments<br/>MasterData, Reports"]
        Middlw["Middleware<br/>Authorization<br/>ErrorHandling"]
    end

    subgraph CoreTest["OrderManagement Tests"]
        UnitT["Unit<br/>FreightCalculatorTests<br/>TaxCalculatorTests"]
        IntegT["Integration<br/>InvoiceWorkflowTests"]
    end

    CoreAPI --> CoreApp
    CoreApp --> CoreDomain
    CoreInfra --> CoreApp
    CoreInfra --> CoreDomain
    CoreTest --> CoreApp
    CoreTest --> CoreDomain
    CoreAPI -.->|"startup"| CoreInfra

    style CoreDomain fill:#F3E5F5
    style CoreApp fill:#FFF3E0
    style CoreInfra fill:#E8F5E9
    style CoreAPI fill:#E3F2FD
    style CoreTest fill:#FCE4EC
```

---

## 9. TỔNG KẾT — Loại biểu đồ × Mục đích

| Diagram | Khi nào dùng | Đối tượng đọc |
|---|---|---|
| **Use Case Diagram** | Định hình scope, actors, relationships | Stakeholder, PM, BA |
| **Sequence Diagram** | Hiểu trình tự gọi giữa các thành phần | Dev, Tech Lead |
| **Class Diagram** | Thiết kế domain model, ERD | Dev, Architect |
| **Activity Diagram** | Mô tả workflow nghiệp vụ phức tạp | BA, QA |
| **State Diagram** | Mô tả vòng đời entity có nhiều trạng thái | BA, Dev, QA |
| **Component Diagram** | Hiểu kiến trúc layer + module | Architect, Tech Lead |
| **Deployment Diagram** | Plan infrastructure | DevOps, Infra |
| **Package Diagram** | Tổ chức code namespace | Dev |

---

## 10. CHECKLIST — Đã có những gì

| # | Diagram | Có ở file | Số diagram |
|---|---|---|---|
| 1 | Use Case Diagram | UML §1 | 1 |
| 2 | Sequence Diagrams | UML §2 (7 cái) + DFD §7 | 8 |
| 3 | Class Diagram | UML §3 | 1 |
| 4 | ERD | DFD §8 | 1 |
| 5 | Activity Diagrams | UML §4 (3 cái) + DFD §10 | 4 |
| 6 | State Machine | UML §5 (3 cái) + DFD §9 | 4 |
| 7 | Component Diagram | UML §6 | 1 |
| 8 | Deployment Diagram | UML §7 | 1 |
| 9 | Package Diagram | UML §8 | 1 |
| 10 | DFD Level 0/1/2 | DFD §1-6 | 6 |
| **TỔNG** | | | **28 biểu đồ** |

---

> **Cách render:** Mọi diagram dùng **Mermaid syntax** — render được tại:
> - VS Code (extension `bierner.markdown-mermaid` hoặc `Markdown Preview Mermaid Support`)
> - GitHub markdown view (auto-render)
> - GitLab, Obsidian, Notion (paste Mermaid block)
> - Mermaid Live Editor: https://mermaid.live
>
> **Document set hoàn chỉnh:**
> 1. [PHAN-TICH-NGHIEP-VU-KE-TOAN.md](PHAN-TICH-NGHIEP-VU-KE-TOAN.md) — Phân tích tóm tắt
> 2. [BRD-KE-TOAN-THUE.md](BRD-KE-TOAN-THUE.md) — Business Requirements
> 3. [DATA-FLOW-KE-TOAN.md](DATA-FLOW-KE-TOAN.md) — DFD, Sequence end-to-end, ERD
> 4. [USE-CASES-KE-TOAN.md](USE-CASES-KE-TOAN.md) — Use Case Specifications
> 5. **[UML-DIAGRAMS-KE-TOAN.md](UML-DIAGRAMS-KE-TOAN.md)** — Bộ UML đầy đủ (this file)
