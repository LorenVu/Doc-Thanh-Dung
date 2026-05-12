# TEST CASES — Module Kế toán & Thuế CrossShip

> **Mã tài liệu:** TC-CS-ACCT-001 | **Phiên bản:** v1.0 | **Ngày:** 2026-05-12
> **Mục đích:** Bộ test case bám theo từng UC để **QA execute** và **Dev viết unit test**.
> **Phạm vi:** Phase 1 (Master Data + Order Pricing) + Phase 2 (Invoice + Payment) + Phase 3 (Reports)
> **Related:** [Use Cases](USE-CASES-KE-TOAN.md) · [BRD](BRD-KE-TOAN-THUE.md) · [Glossary](GLOSSARY.md)

---

## QUY ƯỚC

- **TC ID:** `TC-{UC}-{seq}` (vd: `TC-04-01` = test case 01 của UC-04)
- **Loại:**
  - 🟢 **Happy** — main flow
  - 🟡 **Alt** — alternate flow
  - 🔴 **Negative** — exception/error
  - ⚙️ **Integration** — cross-module
  - 🚀 **Performance** — NFR test
- **Priority:** P0 (smoke), P1 (regression), P2 (edge case)
- **Số tiền dùng `decimal(18,4)` rounding cuối cùng `decimal(18,2)`.**

---

## UC-01 — Quản lý định mức chi phí xe

### Happy path

| TC ID | Loại | Mô tả | Input | Expected Output | Priority |
|---|---|---|---|---|---|
| TC-01-01 | 🟢 | Tạo định mức mới hợp lệ | `VehicleTypeId=8T, ItemCode=PhiHaTang, Amount=350000, EffectiveFrom=2026-06-01` | HTTP 201 + record mới, bản cũ đóng `EffectiveTo=2026-05-31` | P0 |
| TC-01-02 | 🟢 | Đọc danh sách định mức hiện hành | `GET /api/v1/master/vehicle-cost-standards?asOfDate=today` | Trả 168+ rows (21 × 8 ≥) | P0 |
| TC-01-03 | 🟢 | Lọc theo loại xe | `GET /api/v1/master/vehicle-cost-standards?vehicleTypeId=Cont45` | Trả 19-21 rows (chỉ Cont45) | P1 |
| TC-01-04 | 🟢 | Versioning — đọc định mức quá khứ | `GET ?asOfDate=2025-12-31` | Trả định mức trước đợt update gần nhất | P1 |

### Negative

| TC ID | Loại | Mô tả | Input | Expected | Priority |
|---|---|---|---|---|---|
| TC-01-05 | 🔴 | Amount âm | `Amount=-100` | 400 + "Số tiền phải > 0" | P0 |
| TC-01-06 | 🔴 | EffectiveFrom backdate (non-admin) | `EffectiveFrom=2025-01-01, role=Accountant` | 403 "Cần phê duyệt đặc biệt" | P0 |
| TC-01-07 | 🔴 | VehicleTypeId không tồn tại | `VehicleTypeId=999` | 404 | P1 |
| TC-01-08 | 🔴 | User không có quyền | role=Sales | 403 | P0 |

### Alternate

| TC ID | Loại | Mô tả | Input | Expected | Priority |
|---|---|---|---|---|---|
| TC-01-09 | 🟡 | Bulk import từ Excel | Upload file 168 rows | Toast "168 succeeded, 0 failed" | P1 |
| TC-01-10 | 🟡 | Import có row sai | Upload file 168 rows, 3 rows Amount âm | "165 succeeded, 3 failed" + error list | P1 |

---

## UC-02 — Cập nhật tỷ giá

| TC ID | Loại | Mô tả | Input | Expected | Priority |
|---|---|---|---|---|---|
| TC-02-01 | 🟢 | Nhập tỷ giá hôm nay | `Rate=3920, EffectiveDate=today` | 201 + record mới | P0 |
| TC-02-02 | 🟢 | Đọc tỷ giá hôm nay | `GET /api/v1/master/exchange-rates/today` | `{Rate: 3920}` | P0 |
| TC-02-03 | 🟢 | Đọc tỷ giá quá khứ | `GET ?date=2026-04-15` | Rate tại ngày đó | P1 |
| TC-02-04 | 🟡 | Rate biên giới (sanity) | `Rate=2999` | 200 + warning "ngoài khoảng [3000, 5000]" | P1 |
| TC-02-05 | 🔴 | Rate âm | `Rate=-100` | 400 | P0 |
| TC-02-06 | 🟡 | Đã có rate cùng ngày | Insert lần 2 cho today | Confirm dialog → overwrite | P1 |
| TC-02-07 | ⚙️ | Snapshot vào Order | Tạo Order, sau đó đổi rate | `Order.ExchangeRateSnapshot` không đổi | P0 |

---

## UC-03 — Cấu hình tỉ lệ thuế

| TC ID | Loại | Mô tả | Input | Expected | Priority |
|---|---|---|---|---|---|
| TC-03-01 | 🟢 | Tạo cấu hình ImportTax cho HS 6204 | `Kind=ImportTax, HsCodePrefix=6204, Rate=0.20, EffectiveFrom=2026-07-01` | 201 | P0 |
| TC-03-02 | 🟢 | Tra cứu theo prefix dài nhất | `GetRate(hsCode="62046310", today)` | Match prefix "6204" → 20% | P0 |
| TC-03-03 | 🟢 | Default rate khi không match prefix | `GetRate(hsCode="9999")` | Trả default null-prefix rate | P0 |
| TC-03-04 | 🟢 | Versioning VAT 8% → 10% | EffectiveFrom=2026-07-01, Rate=0.10 | Order tạo 30/6 → 8%, tạo 1/7 → 10% | P0 |
| TC-03-05 | 🔴 | Rate > 100% | `Rate=1.5` | 400 + cảnh báo OTP | P1 |
| TC-03-06 | 🔴 | Trùng (HsCodePrefix, Kind) cùng kỳ | Insert thứ 2 | 409 "Phải đóng bản cũ trước" | P1 |

---

## UC-04 — Tạo Order & tính giá tự động

### Test data foundation
```
Master:
  ExchangeRate(today) = 3920
  TaxRateConfig: VAT=8%, TrustFee=1%, ImportTax(6204)=20%, ImportTax(default)=10%
  Agency.TransportPricing.OfficialBorderTrade = {pkg: 10000, pblock: 500000}
  Agency.TransportPricing.UnOfficialBorderTrade = {pkg: 10000, pblock: 500000}
```

### Happy — Chính ngạch

| TC ID | Loại | Mô tả | Input | Expected | Priority |
|---|---|---|---|---|---|
| TC-04-01 | 🟢 | CN basic — 1 item | `transportType=CN, items=[{qty=10, unitPriceCNY=100, KG=50, M³=0.5}], hsCode=6204` | Subtotal=3.920.000; Freight=MAX(500K,250K)=500.000; UT=39.200; NK=784.000; VAT=(3920K+500K+39.2K+784K)×8%=419.456; **Total=5.662.656** | P0 |
| TC-04-02 | 🟢 | CN với Deposit | Như TC-04-01 + Deposit=1.000.000 | Total= 5.662.656 − 1.000.000 = **4.662.656** | P0 |
| TC-04-03 | 🟢 | CN nhiều items | 3 items khác nhau | Subtotal = Σ; Freight tính trên tổng KG/M³ | P1 |
| TC-04-04 | 🟢 | CN với HS không có prefix match | hsCode=9999 | Dùng default ImportTax=10% | P1 |

### Happy — Tiểu ngạch / TMĐT

| TC ID | Loại | Mô tả | Input | Expected | Priority |
|---|---|---|---|---|---|
| TC-04-05 | 🟢 | Tiểu ngạch | `transportType=UB, KG=200, M³=2` | Freight=MAX(2M, 1M)=2.000.000; VAT=160.000; **Total=2.160.000** | P0 |
| TC-04-06 | 🟢 | TMĐT siêu nhẹ | `transportType=Ecommerce, KG=5` | Freight=50K; VAT=4K; Total=54K (free phí giao <20kg) | P1 |

### Edge cases

| TC ID | Loại | Mô tả | Input | Expected | Priority |
|---|---|---|---|---|---|
| TC-04-07 | 🟡 | KG dominant | `KG=1000, M³=0.1` | Freight = 1000×pkg = 10M (KG win) | P1 |
| TC-04-08 | 🟡 | M³ dominant | `KG=10, M³=10` | Freight = 10×pblock = 5M (M³ win) | P1 |
| TC-04-09 | 🟡 | KG = M³ × ratio (tie) | Test rounding | Lấy bên cao hơn, không rounding sai | P2 |
| TC-04-10 | 🟡 | Decimal precision | `unitPriceCNY=1.15, qty=10000, rate=3920` | Subtotal = 45.080.000 (không lệch ±1đ) | P0 |
| TC-04-11 | ⚙️ | Snapshot bất biến | Tạo Order CN → đổi VAT 8%→10% → tạo Order mới | Order cũ vẫn 8%, Order mới 10% | P0 |

### Negative

| TC ID | Loại | Mô tả | Input | Expected | Priority |
|---|---|---|---|---|---|
| TC-04-12 | 🔴 | CN thiếu HsCode | `transportType=CN, hsCode=null` | 400 "HS Code bắt buộc với CN" | P0 |
| TC-04-13 | 🔴 | Không có ExchangeRate hôm nay | Xóa rate today | 400 "Vui lòng cập nhật tỷ giá" | P0 |
| TC-04-14 | 🔴 | KG = 0 | `KG=0, M³=0` | 400 "KG hoặc M³ phải > 0" | P0 |
| TC-04-15 | 🔴 | Quantity = 0 | `qty=0` | 400 | P1 |
| TC-04-16 | 🔴 | UnitPrice âm | `unitPriceCNY=-1` | 400 | P1 |
| TC-04-17 | 🔴 | AgencyId không tồn tại | Random GUID | 404 | P1 |
| TC-04-18 | 🔴 | Deposit > TotalCost | Deposit=999M cho Order 5M | 400 hoặc warning | P2 |

### Performance

| TC ID | Loại | Mô tả | Input | Expected | Priority |
|---|---|---|---|---|---|
| TC-04-19 | 🚀 | Latency single Order | 1 POST | < 200ms (NFR-1) | P1 |
| TC-04-20 | 🚀 | Load 100 concurrent | 100 POST song song | All < 500ms, không có 5xx | P2 |

---

## UC-05 — Sinh hóa đơn từ Order hoàn thành

### Happy

| TC ID | Loại | Mô tả | Setup + Trigger | Expected | Priority |
|---|---|---|---|---|---|
| TC-05-01 | 🟢 | Sinh HĐ cho Retail Order | Order CN, Segment=Retail → `Status=Completed` | Invoice mới `Type=Retail, Status=Issued`, InvoiceLines = OrderItems | P0 |
| TC-05-02 | 🟢 | InvoiceNumber format đúng | TC-05-01 | `InvoiceNumber = HĐ-202605-00001` | P0 |
| TC-05-03 | 🟢 | DueDate = IssueDate + 15 | TC-05-01 | DueDate = today + 15d | P0 |
| TC-05-04 | 🟢 | Snapshot pricing đúng | TC-05-01 | Invoice.Subtotal = Order.Subtotal (từ snapshot) | P0 |
| TC-05-05 | 🟢 | Gộp HĐ FullTruck | 5 Orders cùng BatchId, Segment=FullTruck → tất cả Completed | 1 Invoice duy nhất gắn 5 Orders, Σ amount | P0 |
| TC-05-06 | 🟢 | Deposit cấn trừ | Order có 2 PaymentTransaction(Deposit)=2M trước Completed | Invoice.Deposit=2M, Invoice.AmountPaid=2M, Status=PartiallyPaid | P0 |

### Idempotency

| TC ID | Loại | Mô tả | Setup | Expected | Priority |
|---|---|---|---|---|---|
| TC-05-07 | 🟡 | Event replay không tạo trùng | Trigger event 2 lần | Vẫn chỉ 1 Invoice | P0 |
| TC-05-08 | 🟡 | Race condition 2 events đồng thời | 2 threads cùng trigger | 1 Invoice, 1 thread get exception "already exists" | P1 |

### InvoiceNumber sequence

| TC ID | Loại | Mô tả | Setup | Expected | Priority |
|---|---|---|---|---|---|
| TC-05-09 | 🟢 | Reset đầu tháng | Tạo HĐ ngày 31/5 → 01/6 | `HĐ-202605-00198`, sau đó `HĐ-202606-00001` | P0 |
| TC-05-10 | 🟡 | Concurrent insert | 100 threads cùng sinh HĐ | 100 InvoiceNumber liên tục không trùng | P0 |

### Negative

| TC ID | Loại | Mô tả | Setup | Expected | Priority |
|---|---|---|---|---|---|
| TC-05-11 | 🔴 | Order chưa có Customer | Status=Completed, Customer=null | Skip + log error + alert KT | P1 |
| TC-05-12 | 🔴 | E-Invoice provider down | Phase 4 only | Lưu Invoice với CQTCode=null, retry 15min | P1 |

---

## UC-06 — Ghi nhận thanh toán

### Happy

| TC ID | Loại | Mô tả | Input | Expected | Priority |
|---|---|---|---|---|---|
| TC-06-01 | 🟢 | Trả đủ 1 lần | Invoice 11.028.392 + Payment 11.028.392 | Status=Paid, AmountPaid=11.028.392 | P0 |
| TC-06-02 | 🟢 | Trả thành 2 lần | Payment 5M → Payment 6.028.392 | Sau lần 1: Partial; sau lần 2: Paid | P0 |
| TC-06-03 | 🟢 | Cọc trước khi xuất HĐ | Payment(Type=Deposit, OrderId=X) before Invoice generated | Khi UC-05 chạy: Invoice.Deposit = sum | P0 |
| TC-06-04 | 🟢 | Hoàn tiền | Sau Paid, tạo Payment(Type=Refund, Amount=-3M) | AmountPaid giảm, Status quay về PartiallyPaid | P0 |

### Auto-status transitions

| TC ID | Loại | Mô tả | Setup | Expected Status | Priority |
|---|---|---|---|---|---|
| TC-06-05 | 🟢 | Unpaid → PartiallyPaid | AmountPaid 0 → 5M (TotalAmount 10M) | PartiallyPaid | P0 |
| TC-06-06 | 🟢 | PartiallyPaid → Paid | 5M → 10M | Paid | P0 |
| TC-06-07 | 🟢 | Unpaid → Overdue (passive) | Set DueDate=yesterday, không Payment | Cron set Overdue | P0 |
| TC-06-08 | 🟢 | Overdue → Paid | Trả nốt sau quá hạn | Paid | P0 |
| TC-06-09 | 🟢 | Overdue → BadDebt | Quá 60 ngày + AmountPaid < Total | Cron set BadDebt | P0 |

### Negative

| TC ID | Loại | Mô tả | Input | Expected | Priority |
|---|---|---|---|---|---|
| TC-06-10 | 🔴 | RefCode trùng | Insert 2 lần cùng UNC | 409 "Đã ghi nhận" | P0 |
| TC-06-11 | 🔴 | Invoice đã Paid | Ghi thêm Payment | 400 "Already paid" | P0 |
| TC-06-12 | 🟡 | Amount > Outstanding | Payment 15M cho Invoice còn nợ 10M | Cảnh báo "dư 5M" → confirm để tiếp | P1 |
| TC-06-13 | 🔴 | InvoiceId không tồn tại | Random GUID | 404 | P1 |
| TC-06-14 | 🔴 | Amount = 0 | `amount=0` | 400 | P1 |
| TC-06-15 | 🔴 | Update PaymentTransaction | PUT /payments/{id} | 405 Method Not Allowed (append-only) | P0 |
| TC-06-16 | 🔴 | Delete PaymentTransaction | DELETE /payments/{id} | 405 | P0 |

### Audit

| TC ID | Loại | Mô tả | Expected | Priority |
|---|---|---|---|---|
| TC-06-17 | 🟢 | PaymentTransaction có CreatedBy | Auto-fill từ JWT claim | P0 |
| TC-06-18 | 🟢 | PaymentTransaction có CreatedAt | Auto-fill DateTime.UtcNow | P0 |

---

## UC-07 — Cron cảnh báo công nợ

| TC ID | Loại | Mô tả | Setup | Expected | Priority |
|---|---|---|---|---|---|
| TC-07-01 | 🟢 | Bucket 0-30 | Invoice quá hạn 15 ngày, AmountPaid < Total | Trong aging report bucket 0-30 | P0 |
| TC-07-02 | 🟢 | Bucket 31-60 | 45 ngày | Bucket 31-60, status = Overdue | P0 |
| TC-07-03 | 🟢 | Bucket 61-90 | 75 ngày | Bucket 61-90 | P0 |
| TC-07-04 | 🟢 | Bucket >90 → BadDebt | 100 ngày | Status auto-update BadDebt | P0 |
| TC-07-05 | 🟢 | Email KTT | Có ≥ 1 Overdue | KTT nhận email aggregated | P0 |
| TC-07-06 | 🟢 | Email per-Sales | 3 Sales mỗi người có HĐ overdue | 3 emails riêng, mỗi email chỉ HĐ của Sales đó | P0 |
| TC-07-07 | 🟢 | Customer reminder ≤ 3 lần | ReminderCount=2 → cron chạy | Increment → 3, gửi mail | P1 |
| TC-07-08 | 🟢 | Customer reminder > 3 → skip | ReminderCount=3 | Không gửi mail customer | P1 |
| TC-07-09 | 🟡 | Không có Overdue | All Invoice Paid | Skip + log "No overdue" | P1 |
| TC-07-10 | 🔴 | DB down | Mock DB exception | Retry 3 lần + alert DevOps | P1 |
| TC-07-11 | 🚀 | Performance 10K Invoice | DB có 10K Overdue | Job complete < 5min | P2 |

---

## UC-08 — Báo cáo P&L theo Batch

| TC ID | Loại | Mô tả | Setup | Expected | Priority |
|---|---|---|---|---|---|
| TC-08-01 | 🟢 | P&L 1 batch đơn giản | Batch X: 5 Invoices tổng 100M, Actual cost 60M | Revenue=100M, Cost=60M, Gross=40M, Margin=40% | P0 |
| TC-08-02 | 🟢 | Variance dương | StandardCost=20M, ActualCost=60M | Variance=+40M (vượt định mức) | P0 |
| TC-08-03 | 🟢 | Variance âm | StandardCost=70M, ActualCost=60M | Variance=-10M (tiết kiệm) | P0 |
| TC-08-04 | 🟡 | Batch chưa có Invoice | Mới tạo Batch | Revenue=0, hiển thị "Chưa có dữ liệu" | P1 |
| TC-08-05 | 🟡 | Batch chưa có Actual cost | BCB trống | Hiển thị "Chưa nhập chi phí thực tế" | P1 |
| TC-08-06 | 🚀 | Performance — 1000 Order/Batch | Batch có 1000 Order | Response < 5s (NFR-1) | P1 |
| TC-08-07 | 🟢 | Cache hit | Call 2 lần liên tiếp | Lần 2 < 100ms (memory cache) | P2 |
| TC-08-08 | 🟢 | Export Excel | Click "Export" | File .xlsx download, số liệu giống UI | P0 |
| TC-08-09 | 🟢 | Export PDF | Click "Export PDF" | File .pdf | P1 |

---

## UC-09 — Báo cáo Aging

| TC ID | Loại | Mô tả | Setup | Expected | Priority |
|---|---|---|---|---|---|
| TC-09-01 | 🟢 | Aging theo Customer | 10 Customer, mỗi customer 2-3 Invoice | Bảng pivot theo Customer × 4 buckets | P0 |
| TC-09-02 | 🟢 | Filter by Agency | 2 Agencies | Chỉ Invoice của agency được chọn | P0 |
| TC-09-03 | 🟢 | AsOfDate quá khứ | asOfDate=2026-01-31 | Tính overdue tại thời điểm đó, không phải today | P1 |
| TC-09-04 | 🟢 | Drill-down 1 cell | Click cell "31-60 / Customer X" | List Invoice chi tiết | P1 |
| TC-09-05 | 🟢 | Export Excel với drill-down | Click export | Excel multi-sheet (summary + per-customer detail) | P2 |
| TC-09-06 | 🟡 | Schedule email báo cáo | Cron thứ 2 7:00 | KTT + GD nhận email | P2 |

---

## UC-10 — Hủy/Điều chỉnh hóa đơn

| TC ID | Loại | Mô tả | Setup + Action | Expected | Priority |
|---|---|---|---|---|---|
| TC-10-01 | 🟢 | HĐ điều chỉnh giảm | Invoice gốc 10M, tạo Adjustment delta=-500K | Invoice mới `Type=Adjustment, Amount=-500K`, gốc `Status=Adjusted` | P0 |
| TC-10-02 | 🟢 | HĐ điều chỉnh tăng | delta=+500K | Tương tự + amount dương | P0 |
| TC-10-03 | 🟢 | HĐ thay thế | `Type=Replacement` | Invoice mới với toàn bộ data mới, gốc `Status=Replaced` | P1 |
| TC-10-04 | 🟡 | Auto-approve dưới 5M | delta=-2M | Không cần KTT approve | P1 |
| TC-10-05 | 🟡 | Cần approval > 5M | delta=-10M | KTT nhận notification, chờ approve | P1 |
| TC-10-06 | 🟡 | KTT timeout 24h | KTT không response | Escalate CFO | P2 |
| TC-10-07 | 🔴 | Invoice đã Adjusted | Adjust lần 2 | 400 "Already adjusted" | P0 |
| TC-10-08 | 🟡 | HĐ đã thanh toán đầy đủ | Status=Paid, adjust giảm | Cảnh báo "Cần hoàn tiền trước" → trigger Refund (UC-06) | P0 |
| TC-10-09 | ⚙️ | Gửi HĐ điều chỉnh lên CQT < 48h | Phase 4 | E-Invoice provider call thành công | P1 |
| TC-10-10 | 🔴 | CQT từ chối | Mock provider reject | Lưu lỗi, retry, alert KT | P2 |
| TC-10-11 | 🔴 | HĐ > 1 năm | IssueDate < today - 1y | Yêu cầu approval CFO | P2 |

---

## INTEGRATION TESTS (cross-UC)

| TC ID | Loại | Mô tả | Setup | Expected | Priority |
|---|---|---|---|---|---|
| TC-INT-01 | ⚙️ | End-to-end CN Order | Tạo Order → Completed → auto-Invoice → Payment | Order.Status=Completed, Invoice.Status=Paid, Payment.Status=Confirmed | P0 |
| TC-INT-02 | ⚙️ | End-to-end FullTruck | 5 Orders cùng Batch → all Completed → 1 Invoice → Payment | 1 Invoice ghép, Paid | P0 |
| TC-INT-03 | ⚙️ | Snapshot xuyên suốt | Tạo Order → đổi VAT → Completed → Invoice | Invoice giữ VAT cũ | P0 |
| TC-INT-04 | ⚙️ | Cron + Notification | Set DueDate=yesterday → cron chạy → email | KTT + Sales + Customer nhận mail | P0 |
| TC-INT-05 | ⚙️ | Adjustment + Refund | Paid Invoice → Adjust giảm → Refund | Customer được hoàn tiền | P1 |
| TC-INT-06 | 🚀 | Load test 1000 Orders/giờ | 1000 POST trong 1 giờ | Throughput đạt, latency p95 < 500ms | P2 |

---

## TEST DATA SETUP (cho dev seed)

### Master data tối thiểu để chạy test

```sql
-- ExchangeRate
INSERT INTO exchange_rates (from_currency, to_currency, rate, effective_date)
VALUES ('CNY', 'VND', 3920, CURRENT_DATE);

-- TaxRateConfig
INSERT INTO tax_rate_configs (kind, rate, hs_code_prefix, effective_from)
VALUES
  ('VAT', 0.08, NULL, '2024-07-01'),
  ('TrustFee', 0.01, NULL, '2024-01-01'),
  ('ImportTax', 0.10, NULL, '2024-01-01'),       -- default
  ('ImportTax', 0.20, '6204', '2024-01-01'),     -- quần áo
  ('ImportTax', 0.00, '8517', '2024-01-01');     -- điện tử

-- VehicleCostStandard (sample 8T)
INSERT INTO vehicle_cost_standards (vehicle_type_id, item_code, amount, currency, side, effective_from)
VALUES
  (5, 'KiemDichYTe', 50000, 'VND', 'VN', '2024-01-01'),
  (5, 'HaiQuanB1', 50000, 'VND', 'VN', '2024-01-01'),
  (5, 'BienPhong', 500000, 'VND', 'VN', '2024-01-01'),
  (5, 'PhiHaTang', 300000, 'VND', 'VN', '2024-01-01'),
  -- ... (21 items × 8 types = 168 rows)
```

---

## TEST EXECUTION MATRIX

| Phase | Total TC | P0 (smoke) | P1 (regression) | P2 (edge) | Auto-test possible |
|---|---|---|---|---|---|
| 1 (Master + Order) | 50 | 22 | 18 | 10 | 80% (unit + integration) |
| 2 (Invoice + Payment) | 35 | 18 | 12 | 5 | 90% |
| 3 (Reports) | 16 | 8 | 6 | 2 | 70% (UI test cần Cypress) |
| Integration | 6 | 4 | 1 | 1 | 100% (E2E framework) |
| **TỔNG** | **107** | **52** | **37** | **18** | **~85%** |

---

## SIGN-OFF CHECKLIST trước Go-live

- [ ] 100% P0 pass (52 cases)
- [ ] ≥ 95% P1 pass (35/37 cases)
- [ ] All Performance NFRs đạt
- [ ] KTT ký duyệt test data Master Data
- [ ] Đối soát 10 Invoice mẫu với Excel cũ (số tiền lệch 0 đồng)
- [ ] Smoke test trên production-like environment (staging)
- [ ] Disaster recovery test: backup + restore < 4h (NFR-8)

---

> **Liên kết:**
> - [USE-CASES-KE-TOAN.md](USE-CASES-KE-TOAN.md) — UC specs gốc
> - [BRD-KE-TOAN-THUE.md](BRD-KE-TOAN-THUE.md) §8 — Acceptance Criteria
> - [GLOSSARY.md](GLOSSARY.md) — Thuật ngữ
> - [WORKSHOP-QUESTIONS.md](WORKSHOP-QUESTIONS.md) — Q1 ảnh hưởng TC-04 (UT 1% base)
