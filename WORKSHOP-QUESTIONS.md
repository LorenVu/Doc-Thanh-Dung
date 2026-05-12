# WORKSHOP CHECKLIST — Module Kế toán & Thuế CrossShip

> **Mã tài liệu:** WS-CS-ACCT-001 | **Phiên bản:** v1.0 | **Ngày:** 2026-05-12
> **Mục đích:** Chốt các câu hỏi BLOCKER trước khi start Sprint 1 (Phase 1 Foundation).
> **Thời lượng đề xuất:** 2h
> **Người chuẩn bị:** BA Team (`v.longvn2@vinsmartfuture.tech`)
> **Người tham dự bắt buộc:**
> - Kế toán trưởng (KTT) — quyết định nghiệp vụ
> - CTO / Tech Lead — quyết định kỹ thuật
> - BA Lead — facilitate
>
> **Người tham dự tuỳ chọn:** Sales Manager, Quản lý vận tải, DevOps

---

## CÁCH SỬ DỤNG FILE NÀY

1. Gửi file này cho stakeholder **trước workshop 3 ngày** để họ chuẩn bị.
2. Trong workshop: đi tuần tự từ Q1 → Q12, ghi câu trả lời vào cột **"Quyết định"**.
3. Sau workshop: BA cập nhật quyết định vào `PHAN-TICH-NGHIEP-VU-KE-TOAN.md` + `BRD-KE-TOAN-THUE.md` (đánh version v1.2).
4. Sponsor ký approval BRD → Sprint 1 start.

---

## NHÓM A — BLOCKER NGHIỆP VỤ (Phải trả lời TRƯỚC Sprint 1)

### Q1. Base tính Phí ủy thác NK 1%
**Vì sao quan trọng:** Doc nội bộ đang mâu thuẫn — `PHAN-TICH §2.1` ghi UT × Tiền hàng, nhưng `BR-05 §5` ghi UT × CIF (Tiền hàng + Cước Trung-Việt). Chênh lệch ~5K VND/đơn nhỏ → hàng triệu VND/lô lớn. Sai 1 chỗ → toàn bộ Invoice CN/TMĐT-VAT sai.

| Option | Công thức | Mức độ phổ biến |
|---|---|---|
| **A** | UT = Tiền hàng × 1% | Excel hiện tại đang dùng |
| **B** | UT = (Tiền hàng + Cước Trung-Việt) × 1% | Đúng chuẩn CIF của Luật Hải quan |
| **C** | Khác (cần KTT mô tả) | — |

**Quyết định:** ☐ A   ☐ B   ☐ C: _________________________
**Ghi chú:** _________________________________________

---

### Q2. VAT 8% tạm thời hay vĩnh viễn?
**Vì sao quan trọng:** NQ 142/2024/QH15 giảm VAT 10% → 8% chỉ có hiệu lực đến **30/06/2026**. Sau đó về 10% (trừ khi gia hạn). Hệ thống phải hỗ trợ `TaxRateConfig` versioning.

**Câu hỏi cụ thể:**
- Có cần báo cáo doanh thu theo "trước/sau 30/06/2026" riêng không?
- Khi đổi rate, có cần auto-recalc Invoice đang dở (Issued nhưng chưa Paid) không?

**Quyết định:** ☐ Không recalc — Invoice giữ snapshot 8%   ☐ Recalc theo rate mới   ☐ Khác: _____
**Ghi chú:** _________________________________________

---

### Q3. Hóa đơn điện tử — Lưu trữ + Tích hợp CQT
**Vì sao quan trọng:** NĐ 123/2020/NĐ-CP bắt buộc lưu HĐ điện tử 10 năm. Tự lưu hay outsource cho provider?

**Quyết định:**
- E-Invoice provider: ☐ Viettel SInvoice   ☐ MISA Meinvoice   ☐ VNPT eInvoice   ☐ Khác: _____
- Lưu trữ file XML/PDF: ☐ S3/MinIO internal   ☐ Provider cloud   ☐ Cả 2 (duplicate)
- Phase tích hợp: ☐ Phase 2 (cùng Invoice)   ☐ Phase 4 (sau khi stable)

**Ghi chú:** _________________________________________

---

### Q4. Outstanding tracking — cấp Invoice hay cấp Order?
**Vì sao quan trọng:** Ảnh hưởng schema DB + báo cáo Aging. Excel hiện đang track theo "Mã VĐ" (đơn) nhưng yêu cầu xuất HĐ ghép FullTruck.

**Quyết định:**
- ☐ Cấp Invoice (1 Order có thể có nhiều Invoice gốc + điều chỉnh)
- ☐ Cấp Order (track outstanding ngay từ Order)
- ☐ Cả 2 (Order tổng + Invoice chi tiết)

**Ghi chú:** _________________________________________

---

### Q5. Tỷ giá CNY/VND — manual hay API?
**Vì sao quan trọng:** Quyết định scope Phase 1. Vietcombank không có API public chính thức — phải scrape hoặc dùng API trả phí.

**Quyết định:**
- Phase 1: ☐ Manual input mỗi sáng   ☐ Bán tự động (paste từ VCB UI)
- Phase 4: ☐ Tích hợp API   ☐ Vẫn manual

**Ghi chú:** _________________________________________

---

### Q6. Đại lý xem báo cáo của chính mình?
**Vì sao quan trọng:** Ảnh hưởng phân quyền (Authorization filter ở mọi query report).

**Quyết định:**
- ☐ KHÔNG — đại lý chỉ thấy Order/Invoice của họ, KHÔNG thấy P&L (giữ secret biên lợi nhuận)
- ☐ CÓ — đại lý xem doanh thu nhưng KHÔNG xem cost
- ☐ FULL — đại lý xem cả doanh thu + cost + P&L của mình

**Ghi chú:** _________________________________________

---

### Q7. Xe bể chuyến → công nợ xấu → chi phí?
**Vì sao quan trọng:** Excel ghi "BẬT CẢNH BÁO CÔNG NỢ XẤU" nhưng không nói khi chi phí đã chi xong (TQ + VN) mà thu không được thì xử lý sao.

**Quyết định:**
- Chi phí đã chi: ☐ Ghi nhận lỗ   ☐ Chia đều cho các lô sau   ☐ Khác: _____
- Có trích lập dự phòng nợ phải thu khó đòi (TT 48/2019/TT-BTC)? ☐ Có   ☐ Không

**Ghi chú:** _________________________________________

---

### Q8. Excel có lỗi công thức ô T20 — bản đã duyệt hay nháp?
**Vì sao quan trọng:** Sheet "Mẫu thu khách" cell T20 tham chiếu sai → tổng ~24 nghìn tỷ VND (rõ ràng là lỗi). Nếu đây là bản KTT đã duyệt, có thể có lỗi công thức khác chưa phát hiện → KHÔNG nên dùng làm source of truth.

**Quyết định:**
- ☐ Đây là bản nháp — KTT sẽ gửi bản chính thức ngày: _________________
- ☐ Đây là bản đã duyệt — chỉ ô T20 sai, các ô khác đúng (KTT cam kết)
- ☐ Cần audit lại toàn bộ file Excel trước khi code

**Ghi chú:** _________________________________________

---

## NHÓM B — BLOCKER KỸ THUẬT (Từ Review 2026-05-12)

### Q9. Allocation rule cho Chi phí nội bộ (Overhead) trong P&L
**Vì sao quan trọng:** UC-08 P&L cần `InternalCost` (lương, văn phòng) allocate per batch nhưng chưa có rule cụ thể.

**Quyết định — Allocation key:**
- ☐ Theo KG (chuyến nào nặng hơn gánh nhiều overhead hơn)
- ☐ Theo M³
- ☐ Theo doanh thu (revenue weighted)
- ☐ Theo số Orders
- ☐ Chia đều theo số Batch trong kỳ
- ☐ Khác: _________________________________________

**Quyết định — Cut-off period:** ☐ Tháng (cuối tháng phân bổ)   ☐ Quý   ☐ Real-time

**Quyết định — Loại overhead cần track:**
- ☐ Lương nhân viên
- ☐ Thuê văn phòng + điện nước
- ☐ Marketing
- ☐ Khấu hao tài sản
- ☐ Khác: _________________________________________

**Ghi chú:** _________________________________________

---

### Q10. Gộp Invoice FullTruck — cardinality
**Vì sao quan trọng:** ERD §8 ghi `Order : Invoice` là 1:N (cho phép điều chỉnh) nhưng UC-05 ghi "1 Order = 1 Invoice" cho Retail/Lot. Cần thống nhất.

**Quyết định:**
- ☐ `Order : Invoice` = 1:N (cho phép adjustment/replacement)
- ☐ `Order : Invoice` = 1:1 (adjustment dùng cơ chế khác — VD: log change)

**Khi FullTruck gộp:** Một Invoice gắn nhiều Order?
- ☐ Có — `InvoiceLine` ghi rõ source `OrderId`
- ☐ Không — mỗi Order vẫn có Invoice riêng, chỉ "trình bày" gộp khi in

**Ghi chú:** _________________________________________

---

### Q11. P&L theo Batch hay theo Vehicle (xe cụ thể)?
**Vì sao quan trọng:** UC-08 ghi "P&L theo xe FB7179" nhưng sample data §9-B nói HT229 dùng **4 xe** — vậy P&L "1 xe" lấy doanh thu nào? Cần allocate hay làm theo Batch?

**Quyết định:**
- ☐ Báo cáo theo **Batch (lô)** — 1 lô có thể nhiều xe, tổng doanh thu lô
- ☐ Báo cáo theo **Vehicle** — phải allocate doanh thu giữa xe theo KG/M³
- ☐ Cả 2 — Phase 1 làm theo Batch, Phase 3 thêm Vehicle drill-down

**Ghi chú:** _________________________________________

---

### Q12. CustomerSegment vs InvoiceType — thống nhất?
**Vì sao quan trọng:** Đang có 2 enum tương tự nhưng giá trị khác (PHAN-TICH GAP 7 vs ERD §8). Dev sẽ confused.

**Quyết định:**
- ☐ Dùng chung 1 enum `CustomerSegment` (Retail/Lot/MixedLoad/FullTruck) cho cả Order & Invoice
- ☐ Tách 2 enum — map rõ ràng: `Order.CustomerSegment` (4 giá trị) → `Invoice.Type` (3 giá trị: Retail/Wholesale/FullTruck, trong đó Lot+MixedLoad đều map về Wholesale)

**Ghi chú:** _________________________________________

---

## NHÓM C — CÁC QUYẾT ĐỊNH PHỤ (có thể defer)

| # | Câu hỏi | Decision deadline |
|---|---|---|
| Q13 | DueDate default — 15 ngày global hay per-Agency? | Trước Phase 2 |
| Q14 | Cước nội địa 5K/kg + 500K/m³ — global hay per-Agency? | Trước Phase 1 |
| Q15 | InvoiceNumber format `HĐ-{yyyyMM}-{seq:D5}` — đủ unique? Có cần thêm Agency prefix? | Trước Phase 2 |
| Q16 | Reminder count max 3 — có cần cấu hình per-Customer? | Trước Phase 3 |
| Q17 | BadDebt threshold 60 ngày — có cần per-CustomerSegment? | Trước Phase 3 |
| Q18 | Sao kê ngân hàng — format CSV/Excel của bank nào? | Trước Phase 2 |

---

## DEPENDENCIES — Cần stakeholder cung cấp

| # | Item | Bên cung cấp | Deadline | Status |
|---|---|---|---|---|
| D1 | Bản Excel `RV PM.xlsx` chính thức (đã fix ô T20) | KTT | Trước Sprint 1 | ☐ |
| D2 | Danh sách HS Code + tỉ lệ Thuế NK (50-200 dòng) | Phòng XNK | Trước Sprint 1 | ☐ |
| D3 | Mẫu HĐ XML chuẩn NĐ 123 (file mẫu) | KTT / Provider | Trước Phase 2 | ☐ |
| D4 | API credential e-Invoice (sandbox) | IT Infra | Trước Phase 4 | ☐ |
| D5 | Sao kê NH mẫu 1 tuần (đối soát) | KT | Trước Phase 2 cuối | ☐ |
| D6 | Danh sách Agency + PaymentTermDays hiện hữu | Sales Manager | Trước Phase 2 | ☐ |
| D7 | Snapshot dữ liệu Order/Invoice cũ cho migration | KT + Tech | Trước UAT | ☐ |

---

## OUTPUT EXPECTED SAU WORKSHOP

1. ✅ 12 câu hỏi Q1-Q12 đã có quyết định ghi vào file này.
2. ✅ BA cập nhật `PHAN-TICH-NGHIEP-VU-KE-TOAN.md` + `BRD-KE-TOAN-THUE.md` lên v1.2.
3. ✅ Test Cases UC-04 update theo Q1 (CIF vs Subtotal).
4. ✅ BRD ký duyệt → Sprint 1 start.

---

## MẪU BIÊN BẢN WORKSHOP

```
BIÊN BẢN WORKSHOP — Module Kế toán-Thuế CrossShip
Ngày: __________   Giờ: __________   Phòng/Meeting: __________

Tham dự:
☐ KTT: ________________________
☐ CTO/Tech Lead: ________________________
☐ BA Lead: ________________________
☐ Sales Manager: ________________________
☐ DevOps: ________________________

Quyết định Q1-Q12: (đính kèm file này đã điền)

Action items:
1. ________________________  — Owner: __________  — Due: __________
2. ________________________  — Owner: __________  — Due: __________
3. ________________________  — Owner: __________  — Due: __________

Chữ ký:
KTT: ___________     CTO: ___________     BA: ___________
```

---

> **Related:**
> - [PHAN-TICH-NGHIEP-VU-KE-TOAN.md](PHAN-TICH-NGHIEP-VU-KE-TOAN.md) — gap analysis
> - [BRD-KE-TOAN-THUE.md](BRD-KE-TOAN-THUE.md) — business requirements
> - [USE-CASES-KE-TOAN.md](USE-CASES-KE-TOAN.md) — use case specs
> - [DATA-FLOW-KE-TOAN.md](DATA-FLOW-KE-TOAN.md) — DFD diagrams
> - [UML-DIAGRAMS-KE-TOAN.md](UML-DIAGRAMS-KE-TOAN.md) — UML diagrams (UC/Sequence/Class/Activity/State/Component/Deployment)
