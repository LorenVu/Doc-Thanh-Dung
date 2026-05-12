# BRD — BUSINESS REQUIREMENTS DOCUMENT
## Module Kế toán & Thuế — CrossShip Logistics Platform

| Mục | Thông tin |
|---|---|
| **Tên dự án** | CrossShip — Module Kế toán-Thuế |
| **Mã tài liệu** | BRD-CS-ACCT-001 |
| **Phiên bản** | v1.0 — Draft |
| **Ngày tạo** | 2026-05-12 |
| **Người soạn** | BA Team (`v.longvn2@vinsmartfuture.tech`) |
| **Hệ thống đích** | `crossship-core` (.NET 8, Clean Architecture + DDD) |
| **Nguồn yêu cầu** | `RV PM.xlsx` + Workshop nội bộ |
| **Trạng thái** | Đang chờ duyệt từ Kế toán trưởng + CTO |

---

## 1. EXECUTIVE SUMMARY

### 1.1. Bối cảnh kinh doanh
CrossShip là đơn vị logistics chuyên tuyến vận chuyển hàng hóa **Trung Quốc → Việt Nam** với 4 loại hình (Chính ngạch, Tiểu ngạch, TMĐT, TMĐT xuất VAT). Doanh thu hiện tại đến từ hàng nghìn đơn hàng/tháng nhưng việc **ghi nhận doanh thu, chi phí, công nợ, thuế** đang thực hiện thủ công trên Excel — gây ra:
- Sai sót khi tính cước (quy tắc MAX KG/M³), thuế VAT, ủy thác.
- Không theo dõi được **lợi nhuận/xe** → khó ra quyết định pricing.
- Công nợ quá hạn không được cảnh báo → phát sinh nợ xấu.
- Không tuân thủ NĐ 123/2020/NĐ-CP về **hóa đơn điện tử**.

### 1.2. Mục tiêu nghiệp vụ
1. **Tự động hóa** toàn bộ workflow kế toán từ Order → Invoice → Payment → Báo cáo.
2. **Tuân thủ** pháp luật thuế VN (VAT 8%/10%, Thuế NK theo HS Code, NĐ 123).
3. **Tăng độ chính xác** tính cước/thuế lên 100% (loại bỏ lỗi nhân công).
4. **Cảnh báo sớm** công nợ quá hạn — giảm 50% nợ xấu trong 6 tháng.
5. **Báo cáo P&L** theo xe/lô/đại lý theo thời gian thực.

### 1.3. Phạm vi (Scope)

✅ **In-Scope:**
- Quản lý master data: Định mức chi phí xe, Tỷ giá, Cấu hình thuế, HS Code.
- Sinh hóa đơn từ đơn hàng (Retail/Lot/FullTruck).
- Ghi nhận thanh toán, cọc, hoàn tiền.
- Theo dõi công nợ + cảnh báo quá hạn.
- Báo cáo lợi nhuận theo xe, đại lý, period.
- Tích hợp hóa đơn điện tử (sau).

❌ **Out-of-Scope (Phase này):**
- Tích hợp phần mềm kế toán bên ngoài (MISA, Fast).
- Khai báo thuế trực tiếp với Tổng cục Thuế.
- Quản lý lương nhân viên, BHXH.
- Tài sản cố định, khấu hao.

---

## 2. STAKEHOLDERS

| Vai trò | Quyền & Quan tâm |
|---|---|
| **Kế toán trưởng** | Sponsor — quyết định cấu hình thuế, duyệt báo cáo tài chính, xem P&L tổng. |
| **Kế toán viên** | User chính — nhập tỷ giá hàng ngày, ghi nhận thanh toán, xuất hóa đơn. |
| **Sales / CSKH** | Tạo đơn, theo dõi công nợ khách của mình, gửi nhắc nợ. |
| **Manager đại lý** | Xem P&L đại lý mình quản lý, doanh thu theo period. |
| **Quản lý kho TQ/VN** | Cập nhật trạng thái nhập/xuất kho — trigger sinh hóa đơn. |
| **Giám đốc** | Dashboard tổng — doanh thu, lợi nhuận, công nợ toàn công ty. |
| **Khách hàng** | Nhận hóa đơn điện tử, thanh toán, xem công nợ qua portal (Phase sau). |
| **Cơ quan Thuế** | Bên thứ 3 — nhận hóa đơn điện tử theo NĐ 123. |

---

## 3. BUSINESS OBJECTIVES & KPIs

| ID | Mục tiêu | KPI đo lường | Target 12 tháng |
|---|---|---|---|
| BO-1 | Tự động hóa sinh hóa đơn | % đơn được sinh HĐ tự động | ≥ 95% |
| BO-2 | Giảm sai sót tính thuế | Số lỗi tính thuế/tháng | < 2 lỗi/tháng |
| BO-3 | Giảm nợ xấu | % công nợ quá hạn > 30 ngày | < 3% tổng AR |
| BO-4 | Rút ngắn chu kỳ thu | DSO (Days Sales Outstanding) | ≤ 15 ngày |
| BO-5 | Báo cáo P&L real-time | Thời gian sinh báo cáo P&L 1 xe | < 5 giây |
| BO-6 | Tuân thủ NĐ 123 | % hóa đơn ký số + gửi CQT thành công | 100% |

---

## 4. FUNCTIONAL REQUIREMENTS (FR)

### 4.1. Module Master Data

| ID | Yêu cầu | Mô tả | Ưu tiên |
|---|---|---|---|
| FR-MD-01 | Quản lý định mức chi phí xe | CRUD `VehicleCostStandard` — 21 khoản × 8 loại xe, hỗ trợ versioning theo `EffectiveFrom/To` | 🔴 Must |
| FR-MD-02 | Quản lý tỷ giá ngoại tệ | Nhập tỷ giá CNY/VND hàng ngày, snapshot tại thời điểm tạo Order | 🔴 Must |
| FR-MD-03 | Cấu hình tỉ lệ thuế | VAT (8%/10%), Ủy thác NK (1%), Thuế NK theo HS Code prefix; có hiệu lực theo thời gian | 🔴 Must |
| FR-MD-04 | Cấu hình tài khoản ngân hàng nhận/hoàn | Multiple bank accounts/agency, chỉ định default cho từng loại hình | 🟡 Should |
| FR-MD-05 | Quản lý loại xe + định mức gắn | UI tree: VehicleType → 21 cost lines | 🔴 Must |

### 4.2. Module Đơn hàng & Định giá

| ID | Yêu cầu | Mô tả | Ưu tiên |
|---|---|---|---|
| FR-OR-01 | Tính cước theo MAX(KG, M³) | Service `FreightCalculator` áp dụng quy tắc BR-03 | 🔴 Must |
| FR-OR-02 | Snapshot tỷ giá vào Order | Khi tạo Order CN/TMĐT-VAT, lưu `ExchangeRateSnapshot` bất biến | 🔴 Must |
| FR-OR-03 | Tính thuế NK theo HS Code | Lookup `TaxRateConfig` theo `HsCodePrefix` → tính `ImportTax = Subtotal × Rate` | 🔴 Must |
| FR-OR-04 | Tính VAT trên CIF + Thuế NK | Theo Luật Thuế VN: `VAT = (Subtotal + Freight + TrustFee + Inspection + ImportTax) × VatRate` | 🔴 Must |
| FR-OR-05 | Phân loại khách (Segment) | Field `Order.CustomerSegment ∈ {Retail, Lot, MixedLoad, FullTruck}` | 🟢 Could |
| FR-OR-06 | Free phí giao ≥200kg hoặc <20kg | Logic trong `RouteCostService` | 🟡 Should |

### 4.3. Module Hóa đơn

| ID | Yêu cầu | Mô tả | Ưu tiên |
|---|---|---|---|
| FR-IN-01 | Sinh hóa đơn từ Order | Khi `Order.Status = Completed` → emit `InvoiceShouldBeIssuedEvent` → handler tạo Invoice | 🔴 Must |
| FR-IN-02 | Hóa đơn nguyên xe (FullTruck) | Cho phép gộp nhiều Order trên cùng `BatchId` thành 1 invoice | 🔴 Must |
| FR-IN-03 | Hóa đơn lẻ (Retail/Lot) | 1 Order = 1 Invoice | 🔴 Must |
| FR-IN-04 | Đánh số hóa đơn auto | Format `HĐ-{yyyyMM}-{seq:D5}` reset đầu tháng | 🔴 Must |
| FR-IN-05 | Xuất PDF hóa đơn | Template chứa: thông tin bên bán/mua, dòng chi tiết, tổng, thuế, chữ ký số | 🟡 Should |
| FR-IN-06 | Ký số + gửi CQT | Tích hợp e-Invoice provider (Viettel/MISA-Meinvoice) | 🟢 Could (Phase 4) |
| FR-IN-07 | Hủy/Điều chỉnh hóa đơn | Tạo `InvoiceAdjustment` (HĐ điều chỉnh giảm/tăng) — không xóa | 🟡 Should |

### 4.4. Module Thanh toán & Công nợ

| ID | Yêu cầu | Mô tả | Ưu tiên |
|---|---|---|---|
| FR-PM-01 | Ghi nhận thanh toán | Tạo `PaymentTransaction(InvoiceId, Amount, Method, ReferenceCode)` | 🔴 Must |
| FR-PM-02 | Ghi nhận cọc | `PaymentTransaction.Type = Deposit` — cấn trừ vào Invoice khi xuất | 🔴 Must |
| FR-PM-03 | Hoàn tiền | `PaymentTransaction.Type = Refund` — ghi nhận âm | 🔴 Must |
| FR-PM-04 | Tự động cập nhật `PaymentStatus` | `Unpaid/PartiallyPaid/Paid/Overdue/BadDebt` theo `AmountPaid` vs `TotalAmount` và `DueDate` | 🔴 Must |
| FR-PM-05 | Cron cảnh báo công nợ | Daily job tìm `Invoice.DueDate < today AND PaymentStatus ≠ Paid` → email + notification | 🔴 Must |
| FR-PM-06 | Tự đánh dấu nợ xấu | Sau 60 ngày quá hạn → `BadDebt` | 🟡 Should |
| FR-PM-07 | Đối soát ngân hàng | Upload sao kê + match theo `ReferenceCode` | 🟢 Could |

### 4.5. Module Báo cáo

| ID | Yêu cầu | Mô tả | Ưu tiên |
|---|---|---|---|
| FR-RP-01 | P&L 1 xe (Batch P&L) | `Revenue − StandardCost − ActualCost − Variance` | 🔴 Must |
| FR-RP-02 | Doanh thu theo agency × period × transportType | Pivot table + chart | 🔴 Must |
| FR-RP-03 | Công nợ theo khách hàng | Aging report (0-30, 31-60, 61-90, >90 ngày) | 🔴 Must |
| FR-RP-04 | Báo cáo variance định mức | Chi phí thực tế vs định mức theo loại xe | 🟡 Should |
| FR-RP-05 | Dashboard tổng giám đốc | Doanh thu/Chi phí/Lợi nhuận/Công nợ — daily refresh | 🟡 Should |
| FR-RP-06 | Export Excel/PDF | Tất cả báo cáo | 🔴 Must |
| FR-RP-07 | Schedule email báo cáo | Cron gửi tuần/tháng cho stakeholder | 🟢 Could |

### 4.6. Tích hợp & Migration

| ID | Yêu cầu | Mô tả | Ưu tiên |
|---|---|---|---|
| FR-IT-01 | Migration data từ Excel cũ | Import lịch sử đơn hàng + công nợ từ file Excel | 🟡 Should |
| FR-IT-02 | API tỷ giá Vietcombank | Cron 8h sáng lấy tỷ giá tự động | 🟢 Could |
| FR-IT-03 | Webhook payment gateway | Nhận callback từ VNPay/Momo | 🟢 Could |
| FR-IT-04 | Tích hợp e-Invoice provider | Viettel SInvoice hoặc MISA Meinvoice API | 🟢 Could |

---

## 5. NON-FUNCTIONAL REQUIREMENTS (NFR)

| ID | Loại | Yêu cầu |
|---|---|---|
| NFR-1 | **Performance** | API tính giá Order < 200ms; API sinh báo cáo P&L < 5s |
| NFR-2 | **Availability** | Uptime ≥ 99.5% (giờ làm việc) |
| NFR-3 | **Security** | Mã hóa BankAccount, TaxCode in REST; phân quyền theo Role |
| NFR-4 | **Auditability** | Mọi thay đổi Invoice/Payment phải có audit log (`CreatedBy`, `ModifiedBy`, `Timestamp`) |
| NFR-5 | **Compliance** | Tuân thủ NĐ 123/2020, TT 78/2021, Luật Thuế GTGT |
| NFR-6 | **Localization** | Toàn bộ UI tiếng Việt, hỗ trợ Tiếng Anh phase sau |
| NFR-7 | **Data retention** | Hóa đơn lưu 10 năm (theo NĐ 123); audit log 5 năm |
| NFR-8 | **Backup** | Daily backup DB, RPO ≤ 24h, RTO ≤ 4h |
| NFR-9 | **Scalability** | Hỗ trợ ≥ 100K Invoice/năm, ≥ 1M Order/năm |
| NFR-10 | **Currency precision** | `decimal(18,4)` cho mọi field tiền tệ; làm tròn cuối cùng |

---

## 6. CONSTRAINTS & ASSUMPTIONS

### 6.1. Constraints (Ràng buộc)
- **C-1:** Phải dùng codebase `crossship-core` hiện có, không refactor toàn diện.
- **C-2:** Database PostgreSQL — không đổi sang RDBMS khác.
- **C-3:** VAT 8% theo Nghị quyết 142/2024/QH15 chỉ có hiệu lực đến 30/06/2026 → bắt buộc versioning.
- **C-4:** Hóa đơn điện tử phải tuân thủ format CQT (XML chuẩn).
- **C-5:** Phí ủy thác NK 1% — cần xác nhận base tính (Tiền hàng hay giá CIF).
- **C-6:** Đại lý không được xem dữ liệu của đại lý khác.

### 6.2. Assumptions (Giả định)
- **A-1:** Mỗi `Order` thuộc đúng 1 `Agency` và 1 `TransportType`.
- **A-2:** Tỷ giá CNY/VND nhập tay (Phase 1), tích hợp API tự động sau.
- **A-3:** Khách hàng đã có sẵn (không tạo onboarding mới trong scope này).
- **A-4:** Mỗi `Batch` (xe TQ) chỉ thuộc 1 `TransportType` chính (không lẫn lộn).
- **A-5:** Thanh toán bằng chuyển khoản — không xử lý tiền mặt phase 1.

---

## 7. RISKS & MITIGATION

| ID | Rủi ro | Mức | Mitigation |
|---|---|---|---|
| R-1 | Sai cấu hình thuế gây lệch số tiền hàng loạt | 🔴 Cao | Test data thực 50 mẫu, kế toán trưởng ký duyệt config trước go-live |
| R-2 | Lỗi tỷ giá khi đổi ngày → sai doanh thu | 🔴 Cao | Snapshot tỷ giá vào Order tại thời điểm tạo, không tham chiếu live |
| R-3 | Hóa đơn đã ký số không thể chỉnh sửa | 🟡 TB | Workflow Invoice Adjustment riêng (HĐ điều chỉnh) |
| R-4 | Quá tải cron công nợ khi data lớn | 🟡 TB | Index `Invoice.DueDate, PaymentStatus`; batch xử lý 1000/lần |
| R-5 | Đại lý/sales nhập sai HS Code → sai thuế NK | 🟡 TB | Bắt buộc dùng HS Code Master, validation trước save |
| R-6 | NĐ 123 thay đổi format XML hóa đơn | 🟢 Thấp | Abstract `IEInvoiceProvider` interface, dễ swap |
| R-7 | Migration data cũ thiếu/sai | 🔴 Cao | Có script verify pre/post migration + rollback plan |

---

## 8. ACCEPTANCE CRITERIA

Tính năng được coi là **DONE** khi đạt đủ:

### 8.1. Phase 1 — Foundation
- [ ] CRUD `VehicleCostStandard`, `ExchangeRate`, `TaxRateConfig` qua API.
- [ ] Tính cước Order theo MAX(KG, M³) đúng 100% với 20 test case.
- [ ] Snapshot tỷ giá vào Order — đổi tỷ giá sau không ảnh hưởng Order cũ.
- [ ] Migration EF Core chạy clean trên DB rỗng + DB hiện có.

### 8.2. Phase 2 — Hóa đơn & Công nợ
- [ ] Order Completed → tự sinh Invoice trong < 1s.
- [ ] Ghi nhận Payment → cập nhật `PaymentStatus` đúng logic.
- [ ] Hủy/điều chỉnh hóa đơn theo NĐ 123 (tạo HĐ điều chỉnh, không xóa).
- [ ] Cron cảnh báo công nợ chạy 8h sáng hàng ngày — gửi email đúng người.

### 8.3. Phase 3 — Báo cáo
- [ ] P&L 1 xe sinh < 5s với 1000 Order.
- [ ] Aging report đúng số liệu so với manual SQL.
- [ ] Export Excel giữ format, không sai số decimal.

### 8.4. Phase 4 — Tự động hóa (optional)
- [ ] Ký số HĐ + gửi CQT thành công ≥ 99%.
- [ ] API tỷ giá Vietcombank tự fetch mỗi 8h sáng.

---

## 9. DEPENDENCIES

| Phụ thuộc | Bên cung cấp | Deadline |
|---|---|---|
| Mẫu hóa đơn XML chuẩn NĐ 123 | Kế toán trưởng | Trước Phase 2 start |
| Danh sách HS Code + tỉ lệ thuế NK | Phòng XNK | Trước Phase 1 start |
| API credential e-Invoice provider | IT Infra | Trước Phase 4 start |
| Sao kê ngân hàng mẫu (đối soát) | Kế toán | Trước Phase 2 cuối |
| Stakeholder workshop chốt 12 câu hỏi (xem `WORKSHOP-QUESTIONS.md`) | BA Team | Trước Phase 1 start |

---

## 10. TIMELINE (Indicative)

| Phase | Mô tả | Thời gian | Output |
|---|---|---|---|
| **0** | Workshop + chốt scope | 1 tuần | BRD ký duyệt |
| **1** | Foundation: Master data + Pricing | 4 tuần (2 sprint) | API CRUD + tính cước/thuế đúng |
| **2** | Invoice + Payment + Công nợ | 4 tuần (2 sprint) | Hóa đơn end-to-end |
| **3** | Báo cáo + Dashboard | 2 tuần (1 sprint) | P&L, Aging, Revenue reports |
| **4** | Tích hợp e-Invoice + API tỷ giá | 2-3 tuần | NĐ 123 compliance |
| **5** | UAT + Migration + Go-live | 2 tuần | Production |

**Tổng:** ~15-16 tuần (~4 tháng).

---

## 11. APPROVAL

| Vai trò | Tên | Chữ ký | Ngày |
|---|---|---|---|
| Kế toán trưởng | __________ | __________ | __________ |
| CTO / Tech Lead | __________ | __________ | __________ |
| BA Lead | __________ | __________ | __________ |
| Sponsor (CEO/COO) | __________ | __________ | __________ |

---

> **Related documents:**
> - [PHAN-TICH-NGHIEP-VU-KE-TOAN.md](PHAN-TICH-NGHIEP-VU-KE-TOAN.md) — Phân tích nghiệp vụ + Gap analysis (v1.1)
> - [DATA-FLOW-KE-TOAN.md](DATA-FLOW-KE-TOAN.md) — Sơ đồ luồng dữ liệu (DFD)
> - [USE-CASES-KE-TOAN.md](USE-CASES-KE-TOAN.md) — Đặc tả use cases chi tiết
> - [UML-DIAGRAMS-KE-TOAN.md](UML-DIAGRAMS-KE-TOAN.md) — Bộ UML đầy đủ (UC/Sequence/Class/Activity/State/Component/Deployment)
> - [WORKSHOP-QUESTIONS.md](WORKSHOP-QUESTIONS.md) — **BLOCKER**: 12 câu hỏi cần chốt với stakeholder trước Sprint 1
