# 📚 BA Documentation — Module Kế toán & Thuế CrossShip

> **Dự án:** CrossShip Logistics — Module Kế toán & Thuế
> **Phiên bản:** v1.0 (2026-05-12)
> **Người soạn:** BA Team — `v.longvn2@vinsmartfuture.tech`
> **Hệ thống đích:** `C:\Users\Windows\Desktop\ThanhDung\crossship-core` (.NET 8, Clean Architecture + DDD)
> **Nguồn nghiệp vụ:** `RV PM.xlsx` (5 sheet — định mức + mẫu thu khách + công nợ)

---

## 🗂️ DANH SÁCH TÀI LIỆU

| # | File | Mô tả | Audience | Trạng thái |
|---|---|---|---|---|
| 1 | [PHAN-TICH-NGHIEP-VU-KE-TOAN.md](PHAN-TICH-NGHIEP-VU-KE-TOAN.md) | **Phân tích nghiệp vụ** — Gap analysis, mapping Excel ↔ codebase, đề xuất schema mới | BA, KTT, Tech Lead | ✅ v1.1 |
| 2 | [BRD-KE-TOAN-THUE.md](BRD-KE-TOAN-THUE.md) | **Business Requirements** — 38 FR, 10 NFR, KPIs, Risks, Timeline 16 tuần | Stakeholder, PM | ✅ v1.0 |
| 3 | [USE-CASES-KE-TOAN.md](USE-CASES-KE-TOAN.md) | **10 Use Cases** chuẩn Cockburn (Main/Alt/Exception flow, UI wireframe) | BA, QA, Dev | ✅ v1.0 |
| 4 | [DATA-FLOW-KE-TOAN.md](DATA-FLOW-KE-TOAN.md) | **Data Flow Diagrams** — Context, DFD L0/L1/L2, Sequence end-to-end, ERD | BA, Dev | ✅ v1.0 |
| 5 | [UML-DIAGRAMS-KE-TOAN.md](UML-DIAGRAMS-KE-TOAN.md) | **17 UML diagrams** — Use Case, Sequence (7), Class, Activity, State, Component, Deployment, Package | Dev, Architect | ✅ v1.0 |
| 6 | [TEST-CASES.md](TEST-CASES.md) | **107 test cases** theo UC — Happy/Alt/Negative/Performance | QA, Dev | ✅ v1.0 |
| 7 | [GLOSSARY.md](GLOSSARY.md) | **Thuật ngữ** kế toán + logistics + kỹ thuật — VN/EN mapping | Toàn team | ✅ v1.0 |
| 8 | [WORKSHOP-QUESTIONS.md](WORKSHOP-QUESTIONS.md) | **18 câu hỏi BLOCKER** cần chốt với stakeholder trước Sprint 1 | KTT, CTO, BA | ⚠️ Chờ workshop |
| 📎 | `RV PM.xlsx` | File Excel nghiệp vụ gốc từ KTT | — | 📥 Source |

---

## 🎯 ĐỌC TÀI LIỆU THEO VAI TRÒ

### 👔 Sponsor / CEO / COO
Đọc theo thứ tự:
1. [BRD §1 Executive Summary](BRD-KE-TOAN-THUE.md#1-executive-summary)
2. [BRD §3 KPIs](BRD-KE-TOAN-THUE.md#3-business-objectives--kpis)
3. [BRD §10 Timeline](BRD-KE-TOAN-THUE.md#10-timeline-indicative)
4. [BRD §11 Approval](BRD-KE-TOAN-THUE.md#11-approval) — ký duyệt

**Thời gian đọc:** ~15 phút.

### 💼 Kế toán trưởng (KTT)
Đọc theo thứ tự:
1. [PHAN-TICH-NGHIEP-VU §2 Business Rules](PHAN-TICH-NGHIEP-VU-KE-TOAN.md#2-quy-tắc-tính-toán-business-rules)
2. [WORKSHOP-QUESTIONS](WORKSHOP-QUESTIONS.md) — **chuẩn bị quyết định 18 câu hỏi**
3. [USE-CASES UC-01, UC-03, UC-09, UC-10](USE-CASES-KE-TOAN.md) — các UC KTT trực tiếp dùng
4. [BRD §11 Approval](BRD-KE-TOAN-THUE.md#11-approval)

**Thời gian đọc:** ~1 giờ. **Action:** Chuẩn bị câu trả lời cho 18 câu hỏi Workshop.

### 🧮 Kế toán viên
1. [GLOSSARY](GLOSSARY.md) — thuật ngữ hệ thống
2. [USE-CASES UC-02, UC-06, UC-09, UC-10](USE-CASES-KE-TOAN.md) — các UC vận hành hàng ngày

### 💻 Tech Lead / Architect
Đọc theo thứ tự:
1. [PHAN-TICH §4 Gap Analysis](PHAN-TICH-NGHIEP-VU-KE-TOAN.md) — biết phải xây gì
2. [PHAN-TICH §10 Entry Points](PHAN-TICH-NGHIEP-VU-KE-TOAN.md) — biết động vào file nào
3. [UML §3 Class Diagram + §6 Component](UML-DIAGRAMS-KE-TOAN.md#3-class-diagram) — kiến trúc
4. [DATA-FLOW §8 ERD](DATA-FLOW-KE-TOAN.md) — schema mới
5. [BRD §5 NFR](BRD-KE-TOAN-THUE.md#5-non-functional-requirements-nfr) + [§7 Risks](BRD-KE-TOAN-THUE.md#7-risks--mitigation)
6. [WORKSHOP-QUESTIONS Nhóm B](WORKSHOP-QUESTIONS.md#nhóm-b--blocker-kỹ-thuật-từ-review-2026-05-12) — Q9-Q12

### 👨‍💻 Developer
1. [GLOSSARY](GLOSSARY.md) — đọc trước mọi thứ
2. [USE-CASES](USE-CASES-KE-TOAN.md) — UC mình được assign
3. [UML §2 Sequence Diagrams](UML-DIAGRAMS-KE-TOAN.md#2-sequence-diagrams) — trình tự gọi
4. [TEST-CASES](TEST-CASES.md) — viết unit test bám TC
5. [UML §8 Package Diagram](UML-DIAGRAMS-KE-TOAN.md#8-package-diagram) — biết file nào ở đâu

### 🧪 QA / Tester
1. [USE-CASES](USE-CASES-KE-TOAN.md) — hiểu nghiệp vụ
2. [TEST-CASES](TEST-CASES.md) — 107 TC để execute
3. [BRD §8 Acceptance Criteria](BRD-KE-TOAN-THUE.md#8-acceptance-criteria)
4. [UML §5 State Machines](UML-DIAGRAMS-KE-TOAN.md#5-state-machine-diagrams) — test state transitions

### 📊 BA / PM
Đọc tất cả. Maintain GLOSSARY và WORKSHOP-QUESTIONS sau workshop.

---

## 📐 KIẾN TRÚC TỔNG

```
crossship-core (existing)
└── src/
    ├── OrderManagement.Domain ── đã có Order/Batch/Package/Agency
    ├── OrderManagement.Application
    ├── OrderManagement.Infrastructure
    └── OrderManagement.API

  ⬇️ Bổ sung module Kế toán (đề xuất)

📦 Domain mới:
   + VehicleCostStandard (21 khoản × 8 loại xe)
   + ExchangeRate (tỷ giá CNY/VND)
   + TaxRateConfig (VAT, NK, UT % versioned)
   + Invoice + InvoiceLine
   + PaymentTransaction
   + BatchCostBreakdown

📦 Application mới:
   + Features/Invoices/{Commands, Queries}
   + Features/Payments/
   + Features/Reports/ (BatchPnL, Aging, Revenue)
   + Features/MasterData/
   + Services: FreightCalculator, TaxCalculator,
              InvoiceNumberGenerator, AgingCalculator

📦 Infrastructure mới:
   + EInvoice adapter (Viettel/MISA)
   + Email/SMS adapter
   + Hangfire OverdueAlertJob
   + Vietcombank API client (Phase 4)
```

Chi tiết: [UML §6 Component Diagram](UML-DIAGRAMS-KE-TOAN.md#6-component-diagram)

---

## 🚦 ROADMAP (16 tuần)

```
Phase 0 (1 tuần)  ▓                Workshop + chốt scope + ký BRD
Phase 1 (4 tuần)  ▓▓▓▓             Master Data + Pricing
Phase 2 (4 tuần)      ▓▓▓▓         Invoice + Payment + Công nợ
Phase 3 (2 tuần)          ▓▓       Báo cáo P&L + Aging
Phase 4 (3 tuần)            ▓▓▓    E-Invoice + API tỷ giá
Phase 5 (2 tuần)               ▓▓  UAT + Migration + Go-live
                ─┬───┬───┬───┬───┬───┬───┬───┬─
                 w2  w4  w6  w8  w10 w12 w14 w16
```

Chi tiết: [BRD §10](BRD-KE-TOAN-THUE.md#10-timeline-indicative)

---

## 🔴 BLOCKER CẦN GIẢI QUYẾT NGAY

| # | Item | Owner | Deadline | Status |
|---|---|---|---|---|
| B1 | Workshop 18 câu hỏi với KTT + CTO | BA Lead | Trước Sprint 1 | ⏳ Pending |
| B2 | KTT cung cấp Excel `RV PM.xlsx` đã fix ô T20 | KTT | Trước Sprint 1 | ⏳ |
| B3 | Phòng XNK cung cấp HS Code + Thuế NK (50-200 dòng) | XNK Mgr | Trước Sprint 1 | ⏳ |
| B4 | Sponsor ký duyệt BRD | CEO/COO | Trước Sprint 1 | ⏳ |
| B5 | Chốt allocation rule overhead (Q9) | KTT + CFO | Trước Phase 3 | ⏳ |

**KHÔNG start Sprint 1 nếu B1-B4 chưa xong.**

---

## 📊 THỐNG KÊ TÀI LIỆU

| Metric | Số liệu |
|---|---|
| Tổng số file BA | 8 |
| Tổng số biểu đồ | **28** (DFD: 6, Sequence: 8, UC: 1, Class: 1, ERD: 1, Activity: 4, State: 4, Component: 1, Deployment: 1, Package: 1) |
| Functional Requirements | 38 |
| Non-Functional Requirements | 10 |
| Use Cases | 10 |
| Test Cases | 107 |
| Risks identified | 7 |
| Workshop questions | 18 |
| Business terms documented | ~150 |

---

## 🔄 VERSION HISTORY

| Version | Ngày | Người sửa | Thay đổi |
|---|---|---|---|
| v1.0 | 2026-05-12 | BA Team | Initial release — 8 tài liệu, 28 biểu đồ |
| v1.1 | TBD | — | Sau workshop, cập nhật quyết định Q1-Q18 |
| v1.2 | TBD | — | Sau Sprint 1 review |

---

## 📞 LIÊN HỆ

| Vai trò | Người | Email |
|---|---|---|
| BA Lead | (Tự điền) | v.longvn2@vinsmartfuture.tech |
| Kế toán trưởng | (Workshop) | _________ |
| CTO / Tech Lead | (Workshop) | _________ |
| Sponsor | (Workshop) | _________ |

---

## 🛠️ CÔNG CỤ KHUYẾN NGHỊ

| Mục đích | Tool |
|---|---|
| Đọc Markdown + Mermaid | VS Code + extension `Markdown Preview Mermaid Support` |
| Edit Markdown | VS Code / Obsidian / Typora |
| Render diagram | https://mermaid.live |
| Version control | Git (đề xuất push lên repo nội bộ) |
| Stakeholder review | Convert sang PDF (Pandoc) hoặc Notion |

### Convert sang PDF (1 lệnh)
```powershell
# Cài đặt pandoc + wkhtmltopdf trước
pandoc BRD-KE-TOAN-THUE.md -o BRD.pdf --pdf-engine=wkhtmltopdf -V mainfont="Times New Roman"
```

---

## 🤝 CONTRIBUTING

Khi update tài liệu:
1. ✏️ Sửa file cần update + bump version trong header.
2. 📝 Ghi vào **Version History** trên file đó.
3. 🔗 Nếu thuật ngữ mới → thêm vào [GLOSSARY](GLOSSARY.md).
4. 🔀 Commit message format: `docs(ba): update <FileName> v1.x — <change summary>`.

---

> **Đây là single source of truth cho module Kế toán-Thuế của CrossShip.**
> Mọi câu hỏi nghiệp vụ tham chiếu vào bộ tài liệu này. Discrepancy với code → fix code, không sửa doc.
