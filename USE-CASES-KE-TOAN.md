# USE CASE SPECIFICATIONS — Module Kế toán & Thuế CrossShip

> **Mã tài liệu:** UCS-CS-ACCT-001 | **Phiên bản:** v1.0 | **Ngày:** 2026-05-12
> **Format:** Use Case chuẩn (Cockburn) — Main Flow + Alternate Flow + Exception
> **Related:** [BRD](BRD-KE-TOAN-THUE.md) · [Data Flow](DATA-FLOW-KE-TOAN.md) · [UML Diagrams](UML-DIAGRAMS-KE-TOAN.md)

---

## TÓM TẮT DANH SÁCH USE CASES

| ID | Tên Use Case | Actor chính | Mức ưu tiên | Section |
|---|---|---|---|---|
| **UC-01** | Quản lý định mức chi phí xe | Kế toán trưởng | 🔴 Must | [§1](#uc-01--quản-lý-định-mức-chi-phí-xe) |
| **UC-02** | Cập nhật tỷ giá ngoại tệ | Kế toán viên | 🔴 Must | [§2](#uc-02--cập-nhật-tỷ-giá-ngoại-tệ) |
| **UC-03** | Cấu hình tỉ lệ thuế theo HS Code | Kế toán trưởng | 🔴 Must | [§3](#uc-03--cấu-hình-tỉ-lệ-thuế-theo-hs-code) |
| **UC-04** | Tạo Order & tính giá tự động | Sales/CSKH | 🔴 Must | [§4](#uc-04--tạo-order--tính-giá-tự-động) |
| **UC-05** | Sinh hóa đơn từ Order hoàn thành | System (auto) | 🔴 Must | [§5](#uc-05--sinh-hóa-đơn-từ-order-hoàn-thành) |
| **UC-06** | Ghi nhận thanh toán/cọc/hoàn | Kế toán viên | 🔴 Must | [§6](#uc-06--ghi-nhận-thanh-toáncọchoàn) |
| **UC-07** | Cảnh báo công nợ quá hạn | System (cron) | 🔴 Must | [§7](#uc-07--cảnh-báo-công-nợ-quá-hạn) |
| **UC-08** | Báo cáo P&L theo xe (Batch) | Manager | 🔴 Must | [§8](#uc-08--báo-cáo-pl-theo-xe-batch) |
| **UC-09** | Báo cáo công nợ Aging | Kế toán trưởng | 🔴 Must | [§9](#uc-09--báo-cáo-công-nợ-aging) |
| **UC-10** | Hủy/Điều chỉnh hóa đơn | Kế toán viên | 🟡 Should | [§10](#uc-10--hủyđiều-chỉnh-hóa-đơn) |

---

## UC-01 — Quản lý định mức chi phí xe

| Trường | Giá trị |
|---|---|
| **ID** | UC-01 |
| **Tên** | Quản lý định mức chi phí xe (VehicleCostStandard CRUD) |
| **Actor chính** | Kế toán trưởng |
| **Actor phụ** | Quản lý vận tải |
| **Tần suất** | Thỉnh thoảng (khi thay đổi giá nhà cung cấp) |
| **Mức ưu tiên** | 🔴 Must |
| **Liên quan FR** | FR-MD-01, FR-MD-05 |

### Mô tả
Cho phép Kế toán trưởng quản lý bảng định mức chi phí 21 khoản × 8 loại xe (theo Excel sheet "CHI PHÍ ĐỊNH MỨC"). Hỗ trợ versioning — khi đổi giá thì tạo bản ghi mới với `EffectiveFrom` mới, không sửa bản cũ.

### Preconditions
- User đã đăng nhập với role **AccountantManager** hoặc **Admin**.
- Đã có dữ liệu master `VehicleType` (8 loại xe: 1.5T → CONT 45).

### Postconditions
- ✅ Định mức mới được lưu, có hiệu lực từ `EffectiveFrom`.
- ✅ Audit log ghi nhận thay đổi.
- ❌ Nếu fail → không thay đổi gì.

### Main Flow (Happy Path)
| # | Actor | Hành động | System Response |
|---|---|---|---|
| 1 | KTT | Vào menu "Master Data → Định mức chi phí xe" | Hiển thị grid: rows = 21 ItemCode, cols = 8 VehicleType |
| 2 | KTT | Chọn ô cần đổi (vd: Phí hạ tầng × 8T) | Mở dialog edit |
| 3 | KTT | Nhập `Amount = 350.000`, `EffectiveFrom = 2026-06-01` | Validate: amount > 0, date >= today |
| 4 | System | | Tạo `VehicleCostStandard` mới + đóng bản ghi cũ (`EffectiveTo = 2026-05-31`) |
| 5 | System | | Hiển thị toast "Cập nhật thành công" + reload grid |

### Alternate Flow
- **A1 — Bulk import từ Excel:** Tại bước 1, KTT chọn "Import Excel" → upload file mẫu → System validate từng row → import batch (succeed list + error list).
- **A2 — Copy từ năm trước:** Tại bước 1, "Clone all from 2025" → System tạo bản mới với `EffectiveFrom = 2026-01-01`.

### Exception Flow
- **E1 — Amount âm:** Hiển thị inline error "Số tiền phải > 0".
- **E2 — EffectiveFrom < today:** Cảnh báo "Không thể backdate. Cần phê duyệt đặc biệt" → chặn save (trừ khi role = Admin).
- **E3 — Khóa kế toán đã đóng kỳ:** Nếu `EffectiveFrom` thuộc kỳ kế toán đã đóng → reject.

### Business Rules áp dụng
- BR-MD-01: Định mức có hiệu lực theo thời gian (versioning).
- BR-MD-02: Order đã tạo dùng snapshot — không bị ảnh hưởng khi đổi định mức.

### Data Requirements
- **Input:** `VehicleTypeId`, `ItemCode`, `Amount`, `Currency`, `Side`, `EffectiveFrom`, `Note`.
- **Output:** `VehicleCostStandardId`, `CreatedBy`, `CreatedAt`.

### UI Wireframe (mô tả)
```
┌─────────────────────────────────────────────────────────────┐
│ Định mức chi phí xe   [+ Thêm]  [Import Excel] [Hiệu lực:▾]│
├─────────────────────────────────────────────────────────────┤
│ Khoản mục         │ 1.5T │ 2.5T │ 3.5T │ ... │ Cont 45     │
├─────────────────────────────────────────────────────────────┤
│ Kiểm dịch y tế    │ 20K  │ 25K  │ 30K  │ ... │ 100K        │
│ Hải quan B1       │ 50K  │ 50K  │ 50K  │ ... │ 50K         │
│ Biên phòng        │ 500K │ 500K │ 500K │ ... │ 500K        │
│ ... (21 dòng)                                                │
└─────────────────────────────────────────────────────────────┘
```

---

## UC-02 — Cập nhật tỷ giá ngoại tệ

| Trường | Giá trị |
|---|---|
| **ID** | UC-02 |
| **Tên** | Cập nhật tỷ giá CNY/VND |
| **Actor chính** | Kế toán viên |
| **Tần suất** | Daily (mỗi sáng) |
| **Mức ưu tiên** | 🔴 Must |
| **Liên quan FR** | FR-MD-02 |

### Preconditions
- User có role **Accountant** trở lên.

### Postconditions
- ✅ Tỷ giá mới được lưu với `EffectiveDate = today`.
- ✅ Order tạo sau thời điểm này sẽ dùng tỷ giá mới.

### Main Flow
| # | Actor | Hành động | System |
|---|---|---|---|
| 1 | KT | Vào "Master Data → Tỷ giá" | Hiển thị bảng tỷ giá 30 ngày gần nhất |
| 2 | KT | Click "Thêm tỷ giá hôm nay" | Mở form với `EffectiveDate = today` |
| 3 | KT | Nhập `Rate = 3.920` (tham khảo Vietcombank) | Validate: 3.000 < rate < 5.000 (sanity check) |
| 4 | System | | INSERT `ExchangeRate` + emit `ExchangeRateUpdatedEvent` |
| 5 | System | | Hiển thị tỷ giá vừa thêm trên top grid |

### Alternate Flow
- **A1 — Tự động từ API Vietcombank** (Phase 4): Cron 8h sáng fetch tỷ giá → INSERT auto → notify KT nếu lệch >2% so với ngày trước.
- **A2 — Sửa tỷ giá đã nhập:** Chỉ cho phép sửa nếu chưa có Order nào tạo trong ngày dùng tỷ giá đó. Nếu có → bắt buộc tạo bản ghi điều chỉnh.

### Exception Flow
- **E1 — Rate ngoài khoảng [3.000, 5.000]:** Cảnh báo "Tỷ giá bất thường, vui lòng xác nhận lại" — cho phép confirm để tiếp tục.
- **E2 — Đã có tỷ giá cùng ngày:** Hỏi "Cập nhật tỷ giá hiện có?" → nếu Yes → soft-delete bản cũ + create new (giữ audit).

### Data Requirements
- **Input:** `FromCurrency = "CNY"`, `ToCurrency = "VND"`, `Rate`, `EffectiveDate`, `Source` (Manual / VCB).
- **Output:** `ExchangeRateId`.

### Lưu ý đặc biệt
- **Snapshot vào Order:** Khi tạo `Order` Chính ngạch/TMĐT-VAT, value của `ExchangeRate` tại ngày đó được **copy cứng** vào `Order.ExchangeRateSnapshot`. Sửa tỷ giá sau không ảnh hưởng Order cũ.

---

## UC-03 — Cấu hình tỉ lệ thuế theo HS Code

| Trường | Giá trị |
|---|---|
| **ID** | UC-03 |
| **Actor chính** | Kế toán trưởng |
| **Tần suất** | Hiếm (khi có luật mới) |
| **Mức ưu tiên** | 🔴 Must |
| **Liên quan FR** | FR-MD-03 |

### Preconditions
- User có role **AccountantManager**.

### Postconditions
- ✅ Tỉ lệ thuế mới áp dụng cho Order tạo sau `EffectiveFrom`.

### Main Flow
| # | Actor | Hành động | System |
|---|---|---|---|
| 1 | KTT | Vào "Master Data → Cấu hình thuế" | Hiển thị 3 tab: VAT / Thuế NK / Phí UT |
| 2 | KTT | Chọn tab "Thuế NK" → click "Thêm" | Form: HsCodePrefix, Rate, EffectiveFrom |
| 3 | KTT | Nhập `HsCodePrefix = "6204"` (quần áo), `Rate = 0.20` (20%), `EffectiveFrom = 2026-07-01` | Validate: 0 ≤ Rate ≤ 1; HsCodePrefix exists trong HsCodeMaster |
| 4 | System | | INSERT `TaxRateConfig` + close bản cũ |
| 5 | System | | Hiển thị message + reload |

### Cấu hình mặc định khi go-live (Phase 1)
| Kind | HsCodePrefix | Rate | EffectiveFrom | Note |
|---|---|---|---|---|
| VAT | null (chung) | 0.08 | 2024-07-01 | Theo NQ 142/2024/QH15 |
| VAT | null (chung) | 0.10 | 2026-07-01 | Khi NQ 142 hết hiệu lực |
| TrustFee | null | 0.01 | 2024-01-01 | Cố định 1% |
| ImportTax | null (default) | 0.10 | 2024-01-01 | Default nếu HsCode không match |
| ImportTax | "6204" | 0.20 | 2024-01-01 | Quần áo nữ |
| ImportTax | "8517" | 0.00 | 2024-01-01 | Điện thoại MFN 0% |
| ... | ... | ... | ... | (Khoảng 50-200 dòng tùy phạm vi) |

### Exception Flow
- **E1 — Trùng (HsCodePrefix, Kind) cùng kỳ hiệu lực:** Reject. Yêu cầu đóng bản cũ trước.
- **E2 — Rate > 100%:** Cảnh báo bất thường, cần confirm bằng OTP/2FA.

### Cách tra cứu khi tính Order
```
Order có HsCode = "62046310"
→ Tìm TaxRateConfig theo prefix dài nhất khớp:
  1. Try "62046310" → ko có
  2. Try "6204631" → ko có
  3. Try "620463" → ko có
  4. Try "62046" → ko có
  5. Try "6204" → MATCH → Rate 20%
  6. (Nếu không có → dùng default null prefix)
```

---

## UC-04 — Tạo Order & tính giá tự động

| Trường | Giá trị |
|---|---|
| **ID** | UC-04 |
| **Actor chính** | Sales / CSKH |
| **Tần suất** | Rất cao (hàng trăm/ngày) |
| **Mức ưu tiên** | 🔴 Must |
| **Liên quan FR** | FR-OR-01 → FR-OR-06 |

### Preconditions
- User có role **Sales** hoặc **CSKH**.
- Master data đầy đủ: ExchangeRate, TaxRateConfig, Agency với TransportPricing.

### Postconditions
- ✅ Order được tạo, có `TotalCost` đúng quy tắc.
- ✅ Pricing snapshot (ExchangeRate, TaxRate) được lưu bất biến.
- ✅ Emit `OrderCreatedEvent`.

### Main Flow — Chính ngạch (CN)
| # | Actor | Hành động | System |
|---|---|---|---|
| 1 | Sales | Vào "Đơn hàng → Tạo mới" | Hiển thị form chọn TransportType |
| 2 | Sales | Chọn `TransportType = OfficialBorderTrade` | Show fields đầy đủ: tiền hàng, HS Code, thuế |
| 3 | Sales | Nhập thông tin Order Items: tên hàng, số lượng, đơn giá CNY, KG, M³ | Real-time hiển thị pricing preview |
| 4 | System | (lookup) | Get `ExchangeRate` hôm nay; Get `TaxRateConfig` theo HsCode |
| 5 | System | (calculate) | Tính `Subtotal = Qty × UnitPriceCNY × Rate`<br/>`Freight = MAX(KG×pkg, M³×pblock)`<br/>`TrustFee = Subtotal × 1%`<br/>`ImportTax = Subtotal × ImportTaxRate`<br/>`Vat = (Subtotal+Freight+TrustFee+Inspection+ImportTax) × VatRate`<br/>`Total = sum − Deposit` |
| 6 | Sales | Review pricing preview, click "Tạo Order" | Validate đầy đủ field |
| 7 | System | | INSERT Order + OrderItems + Snapshot |
| 8 | System | | Emit `OrderCreatedEvent`; return `orderId` |
| 9 | Sales | | Nhận xác nhận + mã đơn |

### Alternate Flow — Tiểu ngạch / TMĐT (đơn giản hơn)
- Bỏ qua tiền hàng, HS Code, Thuế NK, Ủy thác.
- Chỉ tính: `Freight + VAT (8%) + Phí khác`.
- Bước 5 đơn giản hóa.

### Exception Flow
- **E1 — Thiếu HsCode khi CN/TMĐT-VAT:** Inline error.
- **E2 — Không có ExchangeRate hôm nay:** Cảnh báo "Vui lòng cập nhật tỷ giá hôm nay trước" + link tới UC-02.
- **E3 — KG hoặc M³ <= 0:** Reject.

### Business Rules
- BR-01, BR-02, BR-03, BR-05, BR-06 (xem PHAN-TICH).

### Acceptance Tests
> ⚠️ **Giả định**: Inspection = 0; UT tính trên Subtotal (theo công thức §2.1 PHAN-TICH — sẽ chốt lại tại Workshop Q1).

| TC | Input | Expected Output |
|---|---|---|
| TC-01 | CN, 10 SP, đơn giá 100 CNY, Rate=3920, KG=50, M³=0.5, pkg=10K, pblock=500K, ImportTax=10%, VAT=8% | Subtotal=3.920.000<br/>Freight=MAX(500K,250K)=500.000<br/>UT=Subtotal×1%=39.200<br/>NK=Subtotal×10%=392.000<br/>VAT base=(3.920.000+500.000+39.200+0+392.000)=4.851.200<br/>VAT=4.851.200×8%=**388.096**<br/>**Total=3.920.000+500.000+39.200+392.000+388.096=5.239.296** |
| TC-02 | Tiểu ngạch, KG=200, M³=2, pkg=10K, pblock=500K | Freight=MAX(2M,1M)=2.000.000<br/>VAT=2.000.000×8%=160.000<br/>**Total=2.160.000** |
| TC-03 | Đổi tỷ giá ngay sau khi save Order | Order vẫn giữ Rate cũ — TotalCost không đổi |
| TC-04 | CN, giống TC-01 nhưng UT tính trên CIF (BR-05) | UT=(3.920.000+500.000)×1%=44.200<br/>VAT base=4.856.200<br/>VAT=**388.496**<br/>**Total=5.244.696** *(dùng để so sánh nếu chốt Q1 theo CIF)* |

---

## UC-05 — Sinh hóa đơn từ Order hoàn thành

| Trường | Giá trị |
|---|---|
| **ID** | UC-05 |
| **Actor chính** | System (event-driven, không có user) |
| **Trigger** | `OrderChangeStatusEvent { Status = Completed }` |
| **Mức ưu tiên** | 🔴 Must |
| **Liên quan FR** | FR-IN-01, FR-IN-02, FR-IN-03, FR-IN-04 |

### Preconditions
- Order đã ở `Status = Completed` (đã giao + ký POD).
- Order chưa có Invoice gắn.

### Postconditions
- ✅ Invoice mới được tạo với `Status = Issued`.
- ✅ InvoiceLines tương ứng OrderItems.
- ✅ Email/notification gửi cho Customer + Sales.

### Main Flow
| # | Step | Logic |
|---|---|---|
| 1 | EventBus dispatch event | Handler `InvoiceGeneratorHandler` nhận |
| 2 | Check idempotent | `SELECT Invoice WHERE OrderId = X` — nếu có → skip |
| 3 | Pull Order + Items + Snapshot | |
| 4 | Determine Invoice Type | Theo `Order.CustomerSegment`:<br/>- Retail/Lot → `Single` (1-1)<br/>- FullTruck → `Aggregated` (gộp theo BatchId) |
| 5 | Nếu Aggregated | Find all Orders cùng `BatchId` chưa có Invoice → cộng dồn |
| 6 | Generate `InvoiceNumber` | Format `HĐ-{yyyyMM}-{seq:D5}` |
| 7 | Compose Invoice | - `Subtotal = Σ OrderItem.TotalAmount`<br/>- `FreightCost = Σ Order.FreightCost`<br/>- `CustomsFee, ImportTax, Vat` từ Order snapshot<br/>- `Deposit = Σ Payment.Type = Deposit của Order`<br/>- `TotalAmount = sum`<br/>- `DueDate = IssueDate + Agency.PaymentTermDays` (default 15)<br/>⚠️ `Agency.PaymentTermDays` chưa có trong code — cần bổ sung trong Gap analysis (xem PHAN-TICH GAP 9) |
| 8 | INSERT Invoice + InvoiceLines | Transaction |
| 9 | (Phase 4) Sign + Send CQT | Call `IEInvoiceProvider.SignAndSend(invoice)` |
| 10 | Generate PDF | Render template |
| 11 | Notify | Email Customer (attach PDF + xml), notify Sales |

### Exception Flow
- **E1 — Order chưa có Customer:** Log error + skip + alert KT.
- **E2 — Provider e-Invoice down:** Lưu Invoice với `Status = Issued, CQTCode = null`; cron retry mỗi 15 phút.
- **E3 — Trùng InvoiceNumber (race condition):** Retry với seq tiếp theo.

### Acceptance
- HĐ phải sinh trong **< 1s** sau event.
- Số tiền HĐ = Order.TotalCost (chính xác đến đồng).

### Edge cases
- **Order bị huỷ sau Completed:** Cần tạo HĐ điều chỉnh giảm (UC-10).
- **Đơn ghép (Mixed Load) — Excel có khái niệm "Doanh thu ghép":** 1 Invoice cho 1 nhóm Order chung Batch nhưng khác Customer? → Cần workshop với KT để xác nhận quy tắc gộp.

---

## UC-06 — Ghi nhận thanh toán/cọc/hoàn

| Trường | Giá trị |
|---|---|
| **ID** | UC-06 |
| **Actor chính** | Kế toán viên |
| **Tần suất** | Cao (chục/ngày) |
| **Mức ưu tiên** | 🔴 Must |
| **Liên quan FR** | FR-PM-01 → FR-PM-04 |

### Preconditions
- Invoice đã tồn tại với `Status = Issued`.
- KT có sao kê ngân hàng (UNC).

### Postconditions
- ✅ `PaymentTransaction` được tạo (append-only).
- ✅ `Invoice.AmountPaid` được cập nhật.
- ✅ `Invoice.PaymentStatus` recalc auto.

### Main Flow — Thanh toán đầy đủ
| # | Actor | Hành động | System |
|---|---|---|---|
| 1 | KT | Vào "Hóa đơn → Tìm HĐ-202605-00198" | Hiển thị chi tiết Invoice + nút "Ghi nhận thanh toán" |
| 2 | KT | Click "Ghi nhận thanh toán" | Mở form: Amount, Method, RefCode, BankAccount, Date |
| 3 | KT | Nhập `Amount = 11.028.392` (đúng TotalAmount), `Method = BankTransfer`, `RefCode = FT26052700123` | Validate |
| 4 | System | | INSERT `PaymentTransaction(Type=Payment)` |
| 5 | System | | UPDATE `Invoice.AmountPaid += Amount` |
| 6 | System | (recalc status) | `AmountPaid >= TotalAmount` → `Status = Paid` |
| 7 | System | | Emit `InvoicePaymentStatusChangedEvent` |
| 8 | System | | Notify Sales "HĐ-... đã thanh toán đầy đủ" |

### Alternate Flow — Thanh toán 1 phần
- Bước 3: `Amount < TotalAmount` → `Status = PartiallyPaid`.

### Alternate Flow — Ghi nhận cọc trước khi xuất HĐ
- Khi Order chưa có Invoice nhưng khách đã cọc trước:
  - Tạo `PaymentTransaction(Type=Deposit, OrderId=X, InvoiceId=null)`.
  - Khi sinh Invoice (UC-05) → cấn trừ vào `Invoice.Deposit`.

### Alternate Flow — Hoàn tiền
- Khi cần hoàn (huỷ đơn, sai số tiền):
  - Tạo `PaymentTransaction(Type=Refund, Amount=<số âm>)`.
  - `Invoice.AmountPaid` giảm tương ứng → có thể chuyển status về `PartiallyPaid` hoặc `Unpaid`.

### Exception Flow
- **E1 — Amount > còn nợ:** Cảnh báo "Đã thanh toán dư X đồng. Tiếp tục?" → cho phép (chuyển sang nợ phải trả khách).
- **E2 — RefCode trùng:** Reject (tránh ghi nhận 2 lần cùng UNC).
- **E3 — Invoice đã `Paid`:** Reject (không cho phép ghi thêm).

### Data Requirements
- **Input:** `InvoiceId` (hoặc OrderId nếu Deposit), `Amount`, `Method`, `ReferenceCode`, `BankAccount`, `TransactionDate`, `Note`.
- **Output:** `PaymentTransactionId`.

### Audit
- Mọi PaymentTransaction phải có `CreatedBy`, `CreatedAt`.
- Không cho phép UPDATE hoặc DELETE — chỉ tạo Refund để bù.

---

## UC-07 — Cảnh báo công nợ quá hạn

| Trường | Giá trị |
|---|---|
| **ID** | UC-07 |
| **Actor chính** | System (cron job daily 8:00) |
| **Actor phụ** | Kế toán trưởng, Sales (nhận thông báo) |
| **Mức ưu tiên** | 🔴 Must |
| **Liên quan FR** | FR-PM-05, FR-PM-06 |

### Preconditions
- Cron scheduler đang chạy.
- Có ít nhất 1 Invoice `Unpaid` hoặc `PartiallyPaid` với `DueDate < today`.

### Main Flow (chi tiết xem [DATA-FLOW §10](DATA-FLOW-KE-TOAN.md))
| # | Step |
|---|---|
| 1 | Cron trigger 8:00 AM |
| 2 | Query: `SELECT * FROM Invoices WHERE PaymentStatus IN (Unpaid, PartiallyPaid) AND DueDate <= today` |
| 3 | Phân loại buckets: 0-30 / 31-60 / 61-90 / >90 ngày quá hạn |
| 4 | Bucket >90 ngày → UPDATE `PaymentStatus = BadDebt` |
| 5 | Aggregate report theo Agency × Customer |
| 6 | Gửi email Aging Report tổng cho Kế toán trưởng |
| 7 | Gửi email per-Sales (chỉ các HĐ họ phụ trách) |
| 8 | SMS/email khách (nếu chưa nhắc >3 lần) — increment `ReminderCount` |
| 9 | Log metrics: số HĐ, tổng tiền, thời gian xử lý |

### Exception Flow
- **E1 — Cron fail (DB down):** Retry 3 lần với exponential backoff; alert DevOps qua Slack.
- **E2 — Email gateway down:** Lưu queue, retry sau 1h.
- **E3 — Khách đã trả nhưng chưa cập nhật:** Cron không biết → sẽ gửi nhắc nhầm. Mitigation: Bot nhận email phản hồi "Đã trả" → tạo ticket cho KT review.

### Configurable Parameters
- **Cron time:** Default 8:00, config được.
- **DueDate buffer:** Default = ngày DueDate; có thể config thành DueDate + 3 ngày grace period.
- **BadDebt threshold:** Default 60 ngày; config được.
- **Max reminder count:** Default 3.

---

## UC-08 — Báo cáo P&L theo xe (Batch)

| Trường | Giá trị |
|---|---|
| **ID** | UC-08 |
| **Actor chính** | Manager / Giám đốc |
| **Tần suất** | Hàng ngày |
| **Mức ưu tiên** | 🔴 Must |
| **Liên quan FR** | FR-RP-01 |

### Preconditions
- Batch có ít nhất 1 Invoice và 1 BatchCostBreakdown.

### Postconditions
- ✅ Báo cáo trả về với 4 thành phần: Revenue / Standard Cost / Actual Cost / Profit.

### Main Flow
| # | Actor | Hành động | System |
|---|---|---|---|
| 1 | Manager | Vào "Báo cáo → P&L theo xe" | Hiển thị filter: BatchNumber/Date Range |
| 2 | Manager | Chọn `Batch = FB7179` | Trigger query |
| 3 | System | (Query 1) | `Revenue = Σ Invoice.TotalAmount WHERE BatchId = X` |
| 4 | System | (Query 2) | `StandardCost = Σ VehicleCostStandard.Amount WHERE VehicleTypeId = batch.VehicleTypeId × stops` |
| 5 | System | (Query 3) | `ActualCost = Σ BatchCostBreakdown.ActualAmount WHERE BatchId = X` |
| 6 | System | (Query 4) | `InternalCost = allocate lương/văn phòng theo tỉ trọng` |
| 7 | System | (compute) | `GrossProfit = Revenue − ActualCost`<br/>`NetProfit = GrossProfit − InternalCost`<br/>`Variance = ActualCost − StandardCost`<br/>`Margin% = NetProfit / Revenue × 100%` |
| 8 | Manager | Xem báo cáo | Display: bảng + chart |
| 9 | Manager | Click "Export PDF/Excel" | Render file + download |

### Sample Output
```
═══════════════════════════════════════════════════
   P&L BÁO CÁO — Xe FB7179 (Cont 45)
   Ngày: 26/03/2026 — 05/04/2026
═══════════════════════════════════════════════════
   DOANH THU (Revenue)
     - Hóa đơn nguyên xe          296.973.360
     - Phí giao hàng phát sinh       4.500.000
                                  ─────────────
     TỔNG DOANH THU                 301.473.360

   GIÁ VỐN ĐỊNH MỨC (Standard Cost)
     - Kiểm dịch y tế VN                100.000
     - Hải quan B1                       50.000
     - Biên phòng                       500.000
     - Tiếp nhận                      2.000.000
     - Phí hạ tầng                      800.000
     - ... (21 dòng)
     - Cộng VN                       12.290.000
     - Cộng TQ (CNY → VND)            8.450.000
                                  ─────────────
     TỔNG ĐỊNH MỨC                   20.740.000

   GIÁ VỐN THỰC TẾ (Actual Cost)
     - Cước vận tải xe              175.008.000
     - Bốc xếp + xe nâng              1.200.000
     - Chi phí TQ thực tế             8.800.000
                                  ─────────────
     TỔNG GIÁ VỐN                   185.008.000

   CHI PHÍ NỘI BỘ (allocated)         5.500.000

   ────────────────────────────────────────────
   GROSS PROFIT     = 301.473.360 − 185.008.000 = 116.465.360
   NET PROFIT       = 116.465.360 − 5.500.000   = 110.965.360
   VARIANCE         = 185.008.000 − 20.740.000  = +164.268.000 (vượt định mức!)
   MARGIN %         = 36.81%
   ────────────────────────────────────────────
```

### Exception Flow
- **E1 — Batch chưa có chi phí thực tế:** Hiển thị "Chưa có dữ liệu chi phí" + nút "Nhập chi phí thực tế".
- **E2 — Query timeout > 5s:** Fallback to cached snapshot (max 24h cũ) + warning.

### Performance Requirements
- Response time **< 5s** với batch có ≤ 1000 Orders.
- Index: `Invoice.BatchId`, `BatchCostBreakdown.BatchId`.

---

## UC-09 — Báo cáo công nợ Aging

| Trường | Giá trị |
|---|---|
| **ID** | UC-09 |
| **Actor chính** | Kế toán trưởng |
| **Tần suất** | Hàng tuần (Thứ 2 sáng) |
| **Mức ưu tiên** | 🔴 Must |
| **Liên quan FR** | FR-RP-03 |

### Preconditions
- Có Invoice trong hệ thống.

### Postconditions
- ✅ Báo cáo aging trả về với 4 buckets.

### Main Flow
| # | Step |
|---|---|
| 1 | KTT vào "Báo cáo → Công nợ Aging" |
| 2 | Filter: AsOfDate (default today), Agency (optional), Customer (optional) |
| 3 | System query: `SELECT * FROM Invoices WHERE PaymentStatus IN (Unpaid, PartiallyPaid, Overdue, BadDebt)` |
| 4 | Compute per Invoice: `overdueDays = AsOfDate − DueDate` |
| 5 | Bucket: 0-30 / 31-60 / 61-90 / >90 |
| 6 | Aggregate by Customer (hoặc Agency) |
| 7 | Display table + chart pie/bar |

### Sample Output
```
═══════════════════════════════════════════════════════════════════
   BÁO CÁO CÔNG NỢ — AGING ANALYSIS    Đến ngày: 12/05/2026
═══════════════════════════════════════════════════════════════════
   Khách hàng         │ Chưa hạn  │ 0-30   │ 31-60  │ 61-90  │ >90   │ Tổng
   ───────────────────┼───────────┼────────┼────────┼────────┼───────┼────────
   Công ty A          │ 50.000K   │ 20.000K│ 5.000K │ -      │ -     │ 75.000K
   Công ty B          │ 30.000K   │ 10.000K│ 8.000K │ 12.000K│ 5.000K│ 65.000K
   Khách lẻ Hà Đông   │ 2.000K    │ 500K   │ -      │ -      │ -     │ 2.500K
   ...                                                             
   ───────────────────┼───────────┼────────┼────────┼────────┼───────┼────────
   TỔNG               │ 82.000K   │30.500K │13.000K │12.000K │5.000K │142.500K
   %                  │  57.5%    │ 21.4%  │  9.1%  │  8.4%  │ 3.5%  │ 100%
```

### Alternate Flow
- **A1 — Export Excel với drill-down:** Mỗi cell click → list Invoice chi tiết.
- **A2 — Schedule email báo cáo:** Thứ 2 sáng 7:00 tự gửi cho KTT + GD.

---

## UC-10 — Hủy/Điều chỉnh hóa đơn

| Trường | Giá trị |
|---|---|
| **ID** | UC-10 |
| **Actor chính** | Kế toán viên |
| **Approve by** | Kế toán trưởng |
| **Tần suất** | Thấp |
| **Mức ưu tiên** | 🟡 Should |
| **Liên quan FR** | FR-IN-07 |
| **Compliance** | NĐ 123/2020/NĐ-CP — Điều 19 |

### Mô tả
Khi phát hiện sai sót trên hóa đơn đã phát hành (sai số tiền, sai thông tin khách), KHÔNG được xóa mà phải tạo **Hóa đơn điều chỉnh** (giảm/tăng) hoặc **Hóa đơn thay thế**.

### Preconditions
- Invoice ở status ≠ `Adjusted`.
- User có role `Accountant` và có approval từ `AccountantManager`.

### Main Flow — HĐ điều chỉnh giảm (vd: ghi nhầm số tiền)
| # | Actor | Hành động | System |
|---|---|---|---|
| 1 | KT | Tìm Invoice cần điều chỉnh | Hiển thị chi tiết |
| 2 | KT | Click "Tạo HĐ điều chỉnh" | Mở form chọn lý do + tạo HĐ mới |
| 3 | KT | Nhập:<br/>- Loại: Adjustment Decrease<br/>- Lý do: "Ghi nhầm tỉ giá"<br/>- Số tiền điều chỉnh: -500.000<br/>- HĐ gốc: HĐ-202605-00198 | Validate |
| 4 | System | | Tạo Invoice mới với `Type = Adjustment`, `OriginalInvoiceId = X` |
| 5 | System | | Đánh dấu Invoice gốc `Status = Adjusted` |
| 6 | System | (Phase 4) | Gửi HĐ điều chỉnh lên CQT |
| 7 | System | | Notify Customer + Sales |

### Main Flow — HĐ thay thế (vd: sai tên khách hoàn toàn)
- Tạo Invoice mới với `Type = Replacement, OriginalInvoiceId = X`.
- Status invoice gốc → `Replaced` (hết hiệu lực).
- Số tiền HĐ mới = nguyên giá trị HĐ gốc (không phải +/-).

### Exception Flow
- **E1 — HĐ đã thanh toán đầy đủ:** Cảnh báo "Cần hoàn tiền cho khách trước. Bạn có muốn tạo phiếu hoàn?" → trigger UC-06 (Refund).
- **E2 — HĐ đã quá 1 năm:** Yêu cầu approval cấp cao hơn (CFO).
- **E3 — CQT từ chối HĐ điều chỉnh:** Lưu lỗi, retry, alert KT.

### Compliance Notes
- Theo **NĐ 123/2020/NĐ-CP**, mọi điều chỉnh/thay thế phải:
  - Có **văn bản thỏa thuận** với khách (đính kèm Invoice).
  - Gửi CQT trong **48 giờ** kể từ khi phát hành.
  - Lưu cả HĐ gốc và HĐ điều chỉnh trong 10 năm.

---

## 12. MATRIX TRUY VẾT (Traceability Matrix)

| Use Case | FR liên quan | BR liên quan | Test Cases | Domain Entity chính |
|---|---|---|---|---|
| UC-01 | FR-MD-01, FR-MD-05 | BR-MD-01 | TC-MD-01..05 | `VehicleCostStandard` |
| UC-02 | FR-MD-02 | — | TC-MD-06..09 | `ExchangeRate` |
| UC-03 | FR-MD-03 | BR-05, BR-06 | TC-MD-10..15 | `TaxRateConfig` |
| UC-04 | FR-OR-01..06 | BR-01..06 | TC-OR-01..20 | `Order`, `OrderItem` |
| UC-05 | FR-IN-01..05 | — | TC-IN-01..10 | `Invoice`, `InvoiceLine` |
| UC-06 | FR-PM-01..04 | — | TC-PM-01..12 | `PaymentTransaction` |
| UC-07 | FR-PM-05, FR-PM-06 | BR-07 | TC-CR-01..05 | `Invoice` (status update) |
| UC-08 | FR-RP-01 | — | TC-RP-01..08 | `Invoice`, `BatchCostBreakdown`, `Batch` |
| UC-09 | FR-RP-03 | — | TC-RP-09..12 | `Invoice` |
| UC-10 | FR-IN-07 | NĐ 123 compliance | TC-IN-11..15 | `Invoice` |

---

## 13. PHỤ LỤC — UI MOCKUP REQUIREMENTS

### Wireframe priority list
1. **UC-01** — Grid 21×8 với cell editing.
2. **UC-04** — Form tạo Order chia 4 step (TransportType → Items → Customer → Review).
3. **UC-08** — Dashboard P&L với chart + drill-down.
4. **UC-09** — Aging table với color coding (xanh/vàng/cam/đỏ).

> UX/UI design sẽ làm sau khi BRD được duyệt — đề xuất dùng Figma + design system Ant Design hoặc Tailwind UI.

---

> **Document set hoàn chỉnh:**
> 1. [PHAN-TICH-NGHIEP-VU-KE-TOAN.md](PHAN-TICH-NGHIEP-VU-KE-TOAN.md) — Gap analysis tóm tắt (v1.1)
> 2. [BRD-KE-TOAN-THUE.md](BRD-KE-TOAN-THUE.md) — Business Requirements
> 3. [DATA-FLOW-KE-TOAN.md](DATA-FLOW-KE-TOAN.md) — Data Flow Diagrams (Mermaid)
> 4. [USE-CASES-KE-TOAN.md](USE-CASES-KE-TOAN.md) — Use Case Specifications (this file)
> 5. **[WORKSHOP-QUESTIONS.md](WORKSHOP-QUESTIONS.md)** — 12 câu hỏi blocker cần chốt trước Sprint 1
>
> **Trạng thái:** v1.1 Draft — đã fix TC-01 math error và inconsistency. Chờ Workshop để chốt Q1-Q12.
