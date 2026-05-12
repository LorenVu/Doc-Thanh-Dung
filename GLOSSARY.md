# GLOSSARY — Thuật ngữ Kế toán & Logistics CrossShip

> **Mã tài liệu:** GLO-CS-ACCT-001 | **Phiên bản:** v1.0 | **Ngày:** 2026-05-12
> **Mục đích:** Thống nhất cách hiểu cho **3 bên** — Nghiệp vụ (KT/Sales) ↔ BA ↔ Dev. Mỗi thuật ngữ có: định nghĩa nghiệp vụ + tên gọi trong code + ví dụ.
> **Related:** [BRD](BRD-KE-TOAN-THUE.md) · [Use Cases](USE-CASES-KE-TOAN.md) · [UML](UML-DIAGRAMS-KE-TOAN.md)

---

## CÁCH ĐỌC BẢNG

| Cột | Ý nghĩa |
|---|---|
| **Thuật ngữ** | Tên dùng trong nghiệp vụ (tiếng Việt + EN nếu có) |
| **Định nghĩa** | Diễn giải nghiệp vụ |
| **Code mapping** | Class/Field/Enum trong `crossship-core` |
| **Ví dụ** | Số liệu/use case minh họa |

---

## A. LOẠI HÌNH VẬN CHUYỂN

| Thuật ngữ | Định nghĩa | Code mapping | Ví dụ |
|---|---|---|---|
| **Chính ngạch (CN)** | Hàng vận chuyển có khai báo hải quan, có hóa đơn TMĐT, đóng thuế NK + VAT đầy đủ. Khách full ops. | `TransportType.OfficialBorderTrade` | Đơn 100 sp quần áo HS 6204 trị giá 45M, đóng NK 20% + VAT 8% |
| **Tiểu ngạch (DTĐ)** | "Đi tay đeo" — vận chuyển qua biên giới không khai báo chính thức. Khách chỉ trả cước + VAT, không có thuế NK. | `TransportType.UnOfficialBorderTrade` | Đơn 50kg phụ kiện, chỉ thu cước 750K + VAT 60K |
| **TMĐT** | Hàng từ shop online TQ (Taobao, Pinduoduo...) → khách lẻ VN. Có ChinaTrackingNumber từ ViettelPost. | `TransportType.Ecommerce` | Đơn 5kg quần áo, cước 75K, free phí giao <20kg |
| **TMĐT xuất VAT** | TMĐT có xuất hóa đơn VAT cho khách doanh nghiệp. | `TransportType.EcommerceExportVAT` | Đơn 200kg đồ điện tử, full ops + VAT |

---

## B. THỰC THỂ NGHIỆP VỤ

| Thuật ngữ | Định nghĩa | Code mapping | Ghi chú |
|---|---|---|---|
| **Đại lý** | Đơn vị trực tiếp ký hợp đồng vận chuyển với CrossShip. Mỗi đại lý có bảng giá riêng. | `Agency` | Có mã code (vd: "BNK"), email, kho nhận hàng |
| **Khách hàng** | Người gửi/nhận hàng cuối — có thể là cá nhân hoặc DN. | `Customer` (VO), `CustomerFk` (entity) | Lưu tên, SĐT, địa chỉ |
| **Người gửi (Sender)** | Bên gửi hàng từ TQ. Với TMĐT auto-generate. | `Sender` (VO) | — |
| **Đơn hàng (Order)** | 1 lần vận chuyển. Có mã VĐ Trung Quốc + Mã đơn nội bộ. | `Order` (AggregateRoot) | Trạng thái: Created → ... → Completed |
| **Mục hàng (Order Item)** | 1 kiện cụ thể trong đơn, dùng cho CN/TMĐT-VAT để khai HS Code chi tiết. | `OrderItem` | 1 Order có nhiều OrderItem |
| **Thùng / Kiện (Package)** | Hộp đóng gói thực tế. 1 thùng chứa nhiều đơn. | `Package` | Có Code, biển số xe in/out |
| **Lô hàng (Batch)** | 1 chuyến xe TQ → VN. Chứa nhiều thùng. | `Batch` | Có ExpectedPackages vs ActualPackages (chênh lệch = thiếu/thừa) |
| **Chuyến giao (Delivery Trip)** | 1 xe VN đi giao hàng cho 1 hoặc nhiều khách. | `DeliveryTrip` | Có VehicleNumber, các DeliveryStop |
| **Điểm giao (Delivery Stop)** | 1 điểm dừng giao hàng trong 1 trip. | `DeliveryStop` | Theo RouteCost |
| **Tuyến đường (Route)** | Đường giao hàng cố định, có đơn giá. | `RouteCost` + `RouteType` | Phân loại Nội thành / Ngoại thành |

---

## C. TÀI CHÍNH — THUẾ — PHÍ

| Thuật ngữ | Định nghĩa | Code mapping | Quy tắc tính |
|---|---|---|---|
| **Tiền hàng (Subtotal)** | Giá trị hàng hóa khai báo. Dùng làm base tính thuế NK. | `Invoice.Subtotal`, `Order.UnitPrice × Quantity × ExchangeRate` | `Σ(Qty × UnitPriceCNY × Rate)` |
| **Cước vận chuyển (Freight)** | Phí vận tải, tính theo quy tắc MAX(KG, M³). | `Invoice.FreightCost` | `MAX(KG × PricePerKg, M³ × PricePerBlock)` |
| **Tỷ giá (Exchange Rate)** | Tỷ giá CNY/VND tại ngày tạo Order. Snapshot bất biến. | `ExchangeRate.Rate`, `Order.ExchangeRateSnapshot` | Vd: 3.920 VND/CNY |
| **Phí ủy thác NK (Trust Fee)** | Phí CrossShip thu hộ thủ tục NK. 1% trên Tiền hàng (hoặc CIF — chờ chốt Q1). | `Invoice.CustomsFee`, `TaxRateConfig.Kind=TrustFee` | `Subtotal × 1%` |
| **Thuế NK (Import Tax)** | Thuế nhập khẩu theo HS Code. | `Invoice.ImportTax`, `TaxRateConfig.Kind=ImportTax` | `Subtotal × Rate(HsCode)` |
| **VAT (Thuế GTGT)** | Thuế giá trị gia tăng. Tính trên (CIF + thuế NK). 8% hiện tại theo NQ 142/2024. | `Invoice.Vat`, `TaxRateConfig.Kind=VAT` | `(Subtotal + Freight + UT + Inspection + ImportTax) × 8%` |
| **Phí kiểm định chuyên ngành (Inspection Fee)** | Phí kiểm dịch/kiểm tra chất lượng — nhập tay. | `Invoice.InspectionFee` (new) | Theo từng HS, KT nhập thủ công |
| **Phí giao hàng (Shipping Fee)** | Phí giao tận nơi tại VN. ≥200kg hoặc <20kg → free. | `AdditionalPrice.ShippingFee` | Theo RouteCost |
| **Đặt cọc (Deposit)** | Khách ứng trước. Cấn trừ vào hóa đơn cuối. | `Invoice.Deposit`, `PaymentTransaction.Type=Deposit` | — |
| **Hóa đơn (Invoice)** | Chứng từ ghi nhận doanh thu chính thức. Format `HĐ-yyyyMM-D5`. | `Invoice` | Tuân thủ NĐ 123/2020 |
| **Hóa đơn điều chỉnh** | HĐ mới ghi delta khi HĐ gốc sai. | `Invoice.Type=Adjustment` | — |
| **Hóa đơn thay thế** | HĐ mới thay toàn bộ HĐ gốc. | `Invoice.Type=Replacement` | — |
| **CIF** | Cost + Insurance + Freight — giá trị hàng tới cảng nhập, dùng để tính thuế NK. | (Computed) | `Subtotal + Freight Trung-Việt` |

---

## D. CÔNG NỢ — THANH TOÁN

| Thuật ngữ | Định nghĩa | Code mapping |
|---|---|---|
| **Đã thanh toán (Paid)** | Khách đã trả đủ TotalAmount. | `PaymentStatus.Paid` |
| **Đã cọc (Deposited / PartiallyPaid)** | Khách trả một phần. | `PaymentStatus.PartiallyPaid` |
| **Công nợ (Unpaid)** | Chưa trả, chưa đến hạn. | `PaymentStatus.Unpaid` |
| **Công nợ quá hạn (Overdue)** | Quá DueDate mà chưa trả đủ. | `PaymentStatus.Overdue` |
| **Công nợ xấu (Bad Debt)** | Quá hạn > 60 ngày, có nguy cơ không thu được. | `PaymentStatus.BadDebt` |
| **Hạn thanh toán (Due Date)** | Ngày hết hạn thanh toán. Default IssueDate + 15 ngày. | `Invoice.DueDate` |
| **DSO** (Days Sales Outstanding) | Số ngày trung bình từ xuất HĐ → thu được tiền. KPI quan trọng. | (Computed) | Target ≤ 15 ngày |
| **Aging Report** | Báo cáo công nợ chia bucket 0-30/31-60/61-90/>90 ngày. | UC-09 | — |
| **Trích lập dự phòng** | Khoản dự phòng cho nợ phải thu khó đòi. TT 48/2019/TT-BTC. | Out of scope Phase 1 | — |
| **UNC (Ủy nhiệm chi)** | Chứng từ chuyển khoản ngân hàng. Dùng làm ReferenceCode. | `PaymentTransaction.ReferenceCode` | — |
| **TK Nhận (Receiving Account)** | Tài khoản ngân hàng nhận tiền khách. | `Invoice.ReceivingBankAccount` (new) | — |
| **TK Hoàn (Refund Account)** | TK dùng để hoàn tiền cho khách. | `Invoice.RefundBankAccount` (new) | — |

---

## E. CHI PHÍ VÀ GIÁ VỐN

| Thuật ngữ | Định nghĩa | Code mapping |
|---|---|---|
| **Định mức (Standard Cost)** | Chi phí chuẩn theo loại xe + khoản mục. 21 khoản × 8 loại xe. | `VehicleCostStandard` (new) |
| **Chi phí thực (Actual Cost)** | Chi phí thực tế chi cho 1 batch. | `BatchCostBreakdown.ActualAmount` (new) |
| **Variance** | Chênh lệch chi phí thực vs định mức. | `BatchCostBreakdown.Variance` |
| **Chi phí TQ (China Cost)** | Khoản chi tại TQ — bằng CNY. | `CostSide.TrungQuoc` |
| **Chi phí VN (Vietnam Cost)** | Khoản chi tại VN — bằng VND. | `CostSide.VietNam` |
| **Chi phí cửa khẩu (Border Gate Cost)** | Phí qua cửa khẩu: kiểm dịch, hải quan, biên phòng, tiếp nhận. | `CostItemCode.{KiemDichYTe, HaiQuanB1, BienPhong, TiepNhan}` |
| **Chi phí thông quan (Customs Clearance Cost)** | Phí khai báo + giám sát hải quan. | `CostItemCode.{TachHS, HQGiamSat}` |
| **Phí bốc xếp** | Phí công nhân bốc dỡ hàng. | `CostItemCode.{CongNhan, BoiDuongCN}` |
| **Phí xe nâng** | Phí thuê xe nâng kho. | `Order.AdditionalPrice` (lưu rời) |
| **Lưu ca** | Phí xe phải lưu lại qua đêm. | `CostItemCode.{LuuCaTQ, LuuCaVN}` |
| **P&L (Profit & Loss)** | Báo cáo lợi nhuận. `Revenue − Cost − Overhead`. | UC-08 |
| **Gross Profit** | Lợi nhuận gộp = Revenue − Direct Cost. | (Computed) |
| **Net Profit** | Lợi nhuận thuần = Gross Profit − Overhead. | (Computed) |
| **Margin %** | Biên lợi nhuận = NetProfit / Revenue × 100%. | (Computed) |
| **Overhead** | Chi phí gián tiếp (lương, văn phòng, marketing). Cần allocation rule — chờ chốt Q9. | `BatchCostAllocation` (Phase 3) |

---

## F. HS CODE & HẢI QUAN

| Thuật ngữ | Định nghĩa | Code mapping |
|---|---|---|
| **HS Code** | Mã phân loại hàng hóa quốc tế (Harmonized System). 8-10 chữ số. | `HsCodeMaster.Code` |
| **HS Code Prefix Matching** | Tra cứu thuế NK theo prefix dài nhất khớp. | `TaxRateConfig.HsCodePrefix` |
| **Form E (CO)** | Giấy chứng nhận xuất xứ ASEAN-China — giảm thuế NK. | `Contract` (Out of Phase 1) |
| **Tách HS** | Khai HS Code khác nhau cho từng nhóm hàng trong 1 xe. | `CostItemCode.TachHS` |
| **MFN** (Most Favored Nation) | Thuế suất ưu đãi WTO. | — |
| **Báo quan** | Khai hải quan. | `OrderStatus.CustomsDeclaration` |
| **Kiểm hóa** | Hải quan kiểm tra thực tế hàng. | `OrderStatus.UnderInspection` |
| **Thông quan** | Hàng được phép vào VN. | `OrderStatus.CustomsCleared` |
| **POD** (Proof of Delivery) | Biên bản giao hàng — chứng minh đã giao thành công. | Trigger `OrderStatus.Completed` |

---

## G. KỸ THUẬT (cho Dev đọc tài liệu BA)

| Thuật ngữ | Định nghĩa BA | Code mapping |
|---|---|---|
| **Aggregate Root** | Entity gốc của 1 cụm dữ liệu liên quan, là entry point. | `AuditedAggregateRoot<Guid>` — Order, Invoice, Batch, Agency |
| **Value Object (VO)** | Object không có ID, định danh bằng giá trị. Immutable. | `record AdditionalPrice`, `record Dimension`, `record Address` |
| **Domain Event** | Sự kiện nghiệp vụ xảy ra trong domain → trigger handlers. | `OrderChangeStatusEvent`, `InvoiceIssuedEvent` |
| **Snapshot** | Copy cứng dữ liệu master tại thời điểm tạo — bất biến sau đó. | `Order.ExchangeRateSnapshot`, `Order.VatRateSnapshot` |
| **Idempotency** | Thao tác thực hiện nhiều lần cho cùng kết quả. | Check `Invoice.OrderId` trước khi tạo HĐ |
| **Outbox Pattern** | Pattern đảm bảo Domain Event được publish ít nhất 1 lần. | EF + background processor |
| **CQRS** | Tách Command (ghi) khỏi Query (đọc). | `Features/Orders/Commands` vs `Queries` |
| **Versioning** | Lưu lịch sử thay đổi master data theo `EffectiveFrom/To`. | `VehicleCostStandard`, `TaxRateConfig`, `ExchangeRate` |

---

## H. PHÁP LÝ — TUÂN THỦ

| Thuật ngữ | Diễn giải | Tác động hệ thống |
|---|---|---|
| **NĐ 123/2020/NĐ-CP** | Quy định về hóa đơn điện tử. | Bắt buộc Invoice có ký số + gửi CQT, lưu 10 năm |
| **TT 78/2021/TT-BTC** | Hướng dẫn NĐ 123 — chi tiết format XML. | Format Invoice XML phải đúng schema |
| **NQ 142/2024/QH15** | Giảm VAT 10% → 8% đến 30/06/2026. | `TaxRateConfig` versioning bắt buộc |
| **TT 48/2019/TT-BTC** | Trích lập dự phòng nợ phải thu khó đòi. | Logic BadDebt + báo cáo dự phòng (Phase sau) |
| **Luật Hải quan 2014** | Quy định khai báo + tính thuế NK. | Base tính UT theo CIF (chờ Q1) |
| **Luật Thuế GTGT** | Cách tính VAT trên hàng nhập khẩu. | `VAT = (CIF + ImportTax) × Rate` |
| **CQT** (Cơ quan Thuế) | Tổng cục Thuế. | Nhận HĐ qua e-Invoice provider |

---

## I. VIẾT TẮT NỘI BỘ

| Viết tắt | Đầy đủ | Ngữ cảnh |
|---|---|---|
| **CN** | Chính ngạch | TransportType |
| **DTĐ** | Đi tay đeo (Tiểu ngạch) | TransportType |
| **TMĐT** | Thương mại điện tử | TransportType |
| **UT** | Ủy thác | Phí UT NK |
| **VC** | Vận chuyển | Cước VC |
| **HĐ** | Hóa đơn | HĐ-202605-00198 |
| **VĐ** | Vận đơn | Mã VĐ TQ |
| **BBGH** | Biên bản giao hàng | = POD |
| **UNC** | Ủy nhiệm chi | Chứng từ thanh toán |
| **TK** | Tài khoản | TK Nhận / TK Hoàn |
| **NK** | Nhập khẩu | Thuế NK |
| **GTGT** | Giá trị gia tăng | = VAT |
| **KTT** | Kế toán trưởng | Stakeholder |
| **KT** | Kế toán viên | User |
| **AR** | Accounts Receivable | Công nợ phải thu |
| **AP** | Accounts Payable | Công nợ phải trả (out of scope) |
| **DSO** | Days Sales Outstanding | KPI công nợ |
| **P&L** | Profit & Loss | Báo cáo lợi nhuận |
| **POD** | Proof of Delivery | = BBGH |
| **PO** | Purchase Order | (out of scope) |
| **CIF** | Cost Insurance Freight | Giá cảng nhập |
| **FOB** | Free On Board | (out of scope) |

---

## J. KÝ HIỆU TRONG TÀI LIỆU

| Ký hiệu | Ý nghĩa |
|---|---|
| 🔴 **Must** | Bắt buộc Phase 1 |
| 🟡 **Should** | Nên có Phase 2-3 |
| 🟢 **Could** | Có thể Phase 4 / sau |
| ✅ | Đã có trong codebase |
| ⚠️ | Có nhưng cần cải tiến |
| ❌ | Chưa có, cần xây |
| 🆕 | Đề xuất mới |
| 🌐 | External system |
| 👤 | Actor (con người) |
| ⏰ | Cron/scheduled job |

---

> **Maintain rule:** Khi gặp thuật ngữ mới trong workshop/meeting → BA thêm vào file này trong vòng 24h. Không để 2 từ chỉ cùng 1 khái niệm tồn tại song song.
>
> **Cross-reference:**
> - [PHAN-TICH-NGHIEP-VU-KE-TOAN.md](PHAN-TICH-NGHIEP-VU-KE-TOAN.md) · [BRD](BRD-KE-TOAN-THUE.md) · [Use Cases](USE-CASES-KE-TOAN.md) · [Data Flow](DATA-FLOW-KE-TOAN.md) · [UML](UML-DIAGRAMS-KE-TOAN.md) · [Workshop](WORKSHOP-QUESTIONS.md)
