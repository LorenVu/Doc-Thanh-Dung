# PHÂN TÍCH NGHIỆP VỤ KẾ TOÁN & THUẾ — CROSSSHIP

> **Tài liệu BA — Bản tóm tắt**
> - **Nguồn nghiệp vụ:** `Doc/RV PM.xlsx` (5 sheet)
> - **Dự án mapping:** `crossship-core/src/OrderManagement.API`
> - **Người soạn:** BA Team — `v.longvn2@vinsmartfuture.tech`
> - **Ngày:** 2026-05-12
> - **Phạm vi:** Nghiệp vụ kế toán đầu vào (giá vốn), đầu ra (doanh thu), thuế (VAT/NK/ủy thác), công nợ — tuyến vận chuyển Trung Quốc → Việt Nam.

---

## 1. TỔNG QUAN NGHIỆP VỤ

CrossShip là nền tảng logistics cross-border China → Vietnam. Sheet `RV PM.xlsx` mô tả **3 trục nghiệp vụ kế toán** cần phản ánh trong hệ thống:

| Trục | Vai trò | Sheet tham chiếu |
|---|---|---|
| **A. Doanh thu** | Thu khách theo loại hình (CN/DTĐ/TMĐT/TMĐT-VAT) — gồm tiền hàng, cước VC, thuế, phí | `Trang tính1`, `Mẫu thu khách` |
| **B. Giá vốn** | Chi phí định mức theo loại xe + chi phí thực phát sinh (TQ + VN) | `CHI PHÍ ĐỊNH MỨC`, `chi phí nhập hàng`, `chi phí nhập nội bộ` |
| **C. Công nợ & Thuế** | VAT 8%, ủy thác NK 1%, thuế NK, tỷ giá CNY/VND, trạng thái thanh toán | `Trang tính1`, `Mẫu thu khách` |

### 1.1. Bốn loại hình vận chuyển (TransportType)

| Loại hình | Mã | Doanh thu phát sinh | Thuế áp dụng |
|---|---|---|---|
| **TMĐT** (Ecommerce) | `Ecommerce = 0` | Chỉ Cước VC + chi phí phát sinh | — |
| **Chính ngạch** (CN) | `OfficialBorderTrade = 1` | Tiền hàng + Cước + Phí UT + Thuế NK + VAT + chi phí | NK, VAT 8%, Ủy thác 1% |
| **Tiểu ngạch** (DTĐ) | `UnOfficialBorderTrade = 2` | Chỉ Cước VC + chi phí phát sinh | — |
| **TMĐT xuất VAT** | `EcommerceExportVAT = 3` | Tiền hàng + Cước + Phí UT + VAT + chi phí | VAT 8%, Ủy thác 1% |

> Enum `TransportType` (`OrderManagement.Domain/Enums/TransportType.cs`) **đã match** với phân loại Excel — không cần thay đổi.

### 1.2. Bốn loại khách hàng (Doanh thu)

Excel phân loại theo quy mô đơn — hiện chưa có enum trong code:
- **Khách lẻ** — đơn nhỏ
- **Khách lô** — theo lô hàng
- **Doanh thu ghép** — nhiều khách ghép 1 chuyến
- **Khách nguyên xe** — bao trọn xe

### 1.3. Bốn trạng thái thanh toán (Công nợ)

| Trạng thái | Ý nghĩa | Hiện trạng code |
|---|---|---|
| ĐÃ THANH TOÁN | Thu đủ | ❌ Chưa có |
| ĐÃ CỌC | Khách ứng trước 1 phần | ❌ Chưa có |
| CÔNG NỢ | Đã giao, chưa thu đủ | ❌ Chưa có |
| CÔNG NỢ XẤU | Quá hạn không thu được | ❌ Chưa có |

> Cần **cảnh báo công nợ quá hạn** (Excel ghi: "BẬT CẢNH BÁO CÔNG NỢ QUÁ HẠN, MÃ KH ĐÃ GIAO HÀNG MÀ CHƯA THU ĐC TIỀN").

---

## 2. QUY TẮC TÍNH TOÁN (Business Rules)

### 2.1. Doanh thu khách Full-Ops (CN / TMĐT-VAT)

```
Tỷ giá CNY → VND               = ExchangeRate (Excel: 3.920)
Tiền hàng (VND)                = Σ(Quantity × UnitPrice_CNY × ExchangeRate)
Cước VC Trung-Việt             = MAX(KG × PricePerKg, M3 × PricePerBlock)
Cước nội địa VN                = MAX(KG × 5.000, M3 × 500.000)
Phí ủy thác NK 1%              = Tiền hàng × 1%   ⚠️ XEM CHÚ THÍCH
Phí kiểm định chuyên ngành     = (nhập tay) — cần entity `Order.InspectionFee`
Thuế NK                        = Tiền hàng × Tax_Rate(HsCode)
VAT 8%                         = (Tiền hàng + Cước + Ủy thác + Kiểm định + Thuế NK) × 8%
─────────────────────────────────────
Tổng phải thu                  = Tiền hàng + Cước Trung-Việt + Cước nội địa
                               + Ủy thác + Kiểm định + Thuế NK + VAT
                               − Đã đặt cọc
```

> ⚠️ **MÂU THUẪN NỘI BỘ — CHỜ WORKSHOP**: Công thức trên ghi UT = Tiền hàng × 1%, nhưng **BR-05 (§5)** ghi UT tính trên giá CIF (Tiền hàng + Cước Trung-Việt). Chênh lệch ~5K VND/đơn nhỏ, hàng triệu VND/lô lớn. Cần chốt trong Workshop câu Q1 (xem `WORKSHOP-QUESTIONS.md`).

### 2.2. Doanh thu khách Ký gửi (DTĐ / TMĐT)

```
Thành tiền cước = KG × PricePerKg (đơn giá 15.000đ/kg ví dụ)
Tổng thu        = Cước + VAT + Chi phí khác phát sinh
                 (KHÔNG cộng tiền hàng, không Thuế NK)
```

### 2.3. Giá vốn 1 xe — Định mức theo loại xe

Excel `CHI PHÍ ĐỊNH MỨC` định nghĩa **21 khoản chi phí** × **8 loại xe** (1.5T → CONT 45).

#### Khối chi phí Việt Nam (VND)
| # | Khoản mục | 1.5T | 2.5T | 3.5T | 5T | 8T | 10T | 18T/Cont20 | Cont45 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Kiểm dịch y tế | 20K | 25K | 30K | 40K | 50K | 50K | 50K | 100K |
| 2 | Hải quan B1 | 50K | 50K | 50K | 50K | 50K | 50K | 50K | 50K |
| 3 | Biên phòng | 500K | 500K | 500K | 500K | 500K | 500K | 500K | 500K |
| 4 | Tiếp nhận (2tr/nhánh) | 2M | 2M | 2M | 2M | 2M | 2M | 2M | 2M |
| 5 | Phí hạ tầng | 150K | 200K | 200K | 300K | 300K | 300K | 500K | 800K |
| 6 | Phí sang tải | 45K | 60K | 60K | 90K | 90K | 90K | 150K | 240K |
| 7 | Tách HS | 1M | 1M | 1M | 1M | 1M | 1M | 1M | 1M |
| 8 | Hải quan giám sát | 5M | 5M | 5M | 5M | 5M | 5M | 5M | 5M |
| 9 | Lưu ca TQ | 30K | 30K | 50K | 50K | 50K | 50K | 100K | 100K |
| 10 | Lưu ca VN | 30K | 30K | 50K | 50K | 50K | 50K | 100K | 100K |
| 11 | Vé bãi VN | — | — | — | — | 150K | 150K | 250K | 400K |
| 12 | Vé bãi TQ | — | — | — | — | — | — | 800K | 2.2M |
| 13 | Công nhân | có palet | có palet | có palet | có palet | xếp chặt | 100K | 100K | 100K |
| 14 | Bồi dưỡng công nhân | 20K | 20K | 20K | 20K | 20K | 20K | 20K | 20K |
| 15 | In biên lai phí | 50K | 50K | 50K | 50K | 50K | 50K | 50K | 50K |
| 16 | Khác | 50K | 50K | 50K | 50K | 50K | 50K | 50K | 50K |
| 17 | Khác | 200K | 200K | 200K | 200K | 200K | 200K | 200K | 200K |
| 18 | Khác | 50K | 50K | 50K | 50K | 50K | 50K | 50K | 50K |
| 19 | Khác | 20K | 20K | 20K | 20K | 20K | 20K | 20K | 20K |

#### Khối chi phí Trung Quốc (CNY)
| Khoản mục | Đơn giá CNY |
|---|---|
| Kiểm dịch y tế TQ | 1.200 |
| Ra muộn hải quan | 500 |
| Còi bạt TQ | 300 |
| Ra muộn biên phòng / Mua tem xe TQ | 700–4.000 (theo loại xe) |

### 2.4. Lợi nhuận 1 xe (mục tiêu báo cáo)

```
Lợi nhuận xe = Σ(Doanh thu các khách trên xe)
             − Σ(Giá vốn định mức theo loại xe)
             − Σ(Chi phí thực phát sinh)
             − Chi phí vận hành DN (nội bộ)
```

---

## 3. MAPPING NGHIỆP VỤ ↔ CODEBASE HIỆN HỮU

| # | Khái niệm nghiệp vụ Excel | Entity / Field trong `crossship-core` | Trạng thái |
|---|---|---|---|
| 1 | Loại hình vận chuyển (CN/DTĐ/TMĐT/TMĐT-VAT) | [TransportType.cs](../crossship-core/src/OrderManagement.Domain/Enums/TransportType.cs) | ✅ Đầy đủ |
| 2 | Đơn hàng — mã VĐ, KG, M3, cước, thuế | [Order.cs](../crossship-core/src/OrderManagement.Domain/Entities/Order.cs) — `TotalWeight`, `Dimension`, `PricePerKg`, `PricePerBlock`, `AdditionalPrice` | ✅ Cơ bản |
| 3 | Mục hàng chi tiết (tên hàng, HS, đơn giá) | [OrderItem.cs](../crossship-core/src/OrderManagement.Domain/Entities/OrderItem.cs) | ✅ Đầy đủ |
| 4 | Thuế NK, VAT, ủy thác, phí XL | [AdditionalPrice.cs](../crossship-core/src/OrderManagement.Domain/ValueObjects/AdditionalPrice.cs) — `ImportTax`, `Vat`, `InvoiceProcessingFee`, `ShippingFee` | ⚠️ Số tiền cuối, **thiếu tỉ lệ %** |
| 5 | Đơn giá theo loại hình | [TransportPricing.cs](../crossship-core/src/OrderManagement.Domain/ValueObjects/TransportPricing.cs) | ✅ Đầy đủ |
| 6 | Đại lý (mã ĐL) | [Agency.cs](../crossship-core/src/OrderManagement.Domain/Entities/Agency.cs) | ✅ Đầy đủ |
| 7 | Đối tác Seller/Buyer (Bên bán/mua) | [Partner.cs](../crossship-core/src/OrderManagement.Domain/Entities/Partner.cs) — `TaxCode`, `BankAccount` | ✅ Đầy đủ |
| 8 | Hợp đồng mua bán (sinh HĐTM, Form E, XML) | [Contract.cs](../crossship-core/src/OrderManagement.Domain/Entities/Contract.cs) + `ContractItem` | ✅ Đầy đủ |
| 9 | Thùng hàng | [Package.cs](../crossship-core/src/OrderManagement.Domain/Entities/Package.cs) | ✅ Đầy đủ |
| 10 | Lô hàng (xe TQ) | [Batch.cs](../crossship-core/src/OrderManagement.Domain/Entities/Batch.cs) | ✅ Đầy đủ |
| 11 | Chuyến giao hàng VN + biển số xe | [DeliveryTrip.cs](../crossship-core/src/OrderManagement.Domain/Entities/DeliveryTrip.cs) | ✅ Đầy đủ |
| 12 | Loại xe + đơn giá vận chuyển | [VehicleType.cs](../crossship-core/src/OrderManagement.Domain/Entities/VehicleType.cs) — `BasePrice`, `PricePerKg`, `PricePerVolume`, `ExtraDropFee` | ⚠️ **Thiếu 21 khoản chi phí định mức** |
| 13 | Tuyến đường + chi phí giao | [RouteCost.cs](../crossship-core/src/OrderManagement.Domain/Entities/RouteCost.cs) — `Price`, `IncidentalCosts` | ✅ Cơ bản |
| 14 | Báo cáo chi phí chuyến | [DeliveryCostReport.cs](../crossship-core/src/OrderManagement.Domain/Entities/DeliveryCostReport.cs) — **class `DeliveryTripCostReport`** — `TransportCost`, `LoadingUnloadingCost`, `IncidentalCost` | ⚠️ Gộp chung, **không tách 21 khoản mục** |
| 15 | Trạng thái thông quan | [OrderStatus.cs](../crossship-core/src/OrderManagement.Domain/Enums/OrderStatus.cs) — `CustomsDeclaration`, `UnderInspection`, `CustomsCleared` | ✅ Đầy đủ |
| 16 | HS Code | [HsCodeMaster.cs](../crossship-core/src/OrderManagement.Domain/Entities/HsCodeMaster.cs) + `HsCodeCriteria` | ✅ Đầy đủ |

---

## 4. GAP ANALYSIS — Những thứ THIẾU so với Excel

### 🔴 GAP 1 — Master data Chi phí định mức theo loại xe
**Hiện trạng:** `VehicleType` chỉ có 4 trường giá (`BasePrice`, `PricePerKg`, `PricePerVolume`, `ExtraDropFee`).
**Yêu cầu:** Excel cần lưu **21 khoản chi phí × 8 loại xe** với khả năng versioning (giá thay đổi theo thời gian).
**Đề xuất entity mới:**
```csharp
// OrderManagement.Domain/Entities/VehicleCostStandard.cs
public class VehicleCostStandard : BaseEntity<Guid> {
    public int VehicleTypeId { get; private set; }     // FK → VehicleType
    public CostItemCode ItemCode { get; private set; } // enum: KiemDichYTe, HaiQuanB1, BienPhong...
    public decimal Amount { get; private set; }
    public CurrencyCode Currency { get; private set; } // VND | CNY
    public CostSide Side { get; private set; }         // TrungQuoc | VietNam
    public DateOnly EffectiveFrom { get; private set; }
    public DateOnly? EffectiveTo { get; private set; }
    public string? Note { get; private set; }
}

public enum CostItemCode {
    KiemDichYTe = 1, HaiQuanB1, BienPhong, TiepNhan, PhiHaTang,
    PhiSangTai, TachHS, HaiQuanGiamSat, LuuCaTQ, LuuCaVN,
    VeBaiVN, VeBaiTQ, CongNhan, BoiDuongCN, InBienLai,
    KiemDichTQ, RaMuonHaiQuan, CoiBatTQ, RaMuonBienPhong, TemXeTQ
}
```

### 🔴 GAP 2 — Tỷ giá ngoại tệ (CNY/VND)
**Hiện trạng:** Không có entity tỷ giá. Excel ghi 3.920 và 3.408 (2 tỷ giá ở 2 thời điểm).
**Đề xuất:**
```csharp
public class ExchangeRate : BaseEntity<int> {
    public string FromCurrency { get; private set; } // "CNY"
    public string ToCurrency { get; private set; }   // "VND"
    public decimal Rate { get; private set; }        // 3920
    public DateOnly EffectiveDate { get; private set; }
    public string Source { get; private set; }       // "ManualInput" | "VietcombankAPI"
}
```
**Cách dùng:** Khi tạo `Order` Chính ngạch / TMĐT-VAT, snapshot tỷ giá vào `Order.ExchangeRateSnapshot` để bất biến.

### 🔴 GAP 3 — Hóa đơn (Invoice) & Biên bản giao hàng (POD)
**Hiện trạng:** Chỉ có `Order.TotalCost` — không có entity Hóa đơn xuất, không lưu lịch sử công nợ.
**Excel yêu cầu:** "Cần xuất hóa đơn + BBGH (biên bản giao hàng)".
**Đề xuất:**
```csharp
public class Invoice : AuditedAggregateRoot<Guid> {
    public string InvoiceNumber { get; private set; }     // HĐ 198
    public Guid? AgencyId { get; private set; }
    public Guid? CustomerId { get; private set; }
    public Guid? BatchId { get; private set; }            // gắn xe TQ nếu là invoice nguyên xe
    public DateOnly IssueDate { get; private set; }
    public InvoiceType Type { get; private set; }         // Retail | Wholesale | FullTruck
    public decimal Subtotal { get; private set; }         // Tiền hàng
    public decimal FreightCost { get; private set; }      // Cước
    public decimal CustomsFee { get; private set; }       // UT 1%
    public decimal ImportTax { get; private set; }        // NK
    public decimal Vat { get; private set; }              // VAT 8%
    public decimal Deposit { get; private set; }          // Đã cọc
    public decimal TotalAmount { get; private set; }
    public decimal AmountPaid { get; private set; }
    public decimal Outstanding => TotalAmount - AmountPaid;
    public PaymentStatus PaymentStatus { get; private set; }
    public DateOnly? DueDate { get; private set; }
    public List<InvoiceLine> Lines { get; private set; } = new();
}

public enum PaymentStatus {
    Unpaid = 0,        // Công nợ
    PartiallyPaid = 1, // Đã cọc
    Paid = 2,          // Đã thanh toán
    Overdue = 3,       // Công nợ quá hạn
    BadDebt = 4        // Công nợ xấu
}
```

### 🔴 GAP 4 — Cấu hình tỉ lệ thuế
**Hiện trạng:** `AdditionalPrice.Vat / ImportTax` là **số tiền cuối**, không có tỉ lệ %. Khi tỉ lệ VAT đổi (8% → 10%) phải sửa code.
**Đề xuất:**
```csharp
public class TaxRateConfig : BaseEntity<int> {
    public TaxKind Kind { get; private set; }     // VAT | ImportTax | TrustFee
    public decimal Rate { get; private set; }     // 0.08 = 8%
    public string? HsCodePrefix { get; private set; } // null = áp dụng chung
    public DateOnly EffectiveFrom { get; private set; }
    public DateOnly? EffectiveTo { get; private set; }
}
```

### 🟡 GAP 5 — Báo cáo chi phí 1 xe (Profit per Truck)
**Hiện trạng:** `DeliveryTripCostReport` chỉ có 3 trường gộp (Transport, LoadingUnloading, Incidental).
**Excel cần:** Tách 21 khoản chi phí chi tiết để đối soát với định mức + link tới doanh thu cùng xe TQ.
**Đề xuất:**
- Bổ sung entity `BatchCostBreakdown` ghi 21 dòng chi phí thực tế theo `BatchId`.
- Tạo Query `GetBatchProfitReport(batchId)` trả: `Revenue / Cost / Variance vs Standard / Margin`.

### 🟡 GAP 6 — Tài khoản nhận / Tài khoản hoàn
**Hiện trạng:** `Partner.BankAccount` chỉ 1 tài khoản.
**Excel cần:** Tách "TK NHẬN" và "TK HOÀN" cho từng đơn (vì có thể khách chuyển sai/hoàn lại).
**Đề xuất:** Thêm vào `Invoice`:
```csharp
public string? ReceivingBankAccount { get; private set; }
public string? RefundBankAccount { get; private set; }
```

### 🟢 GAP 7 — Phân loại khách hàng (Retail/Lot/Mixed/FullTruck)
**Hiện trạng:** Chưa có enum phân khúc khách.
**Đề xuất:**
```csharp
public enum CustomerSegment {
    Retail = 1,      // Khách lẻ
    Lot = 2,         // Khách lô
    MixedLoad = 3,   // Doanh thu ghép
    FullTruck = 4    // Khách nguyên xe
}
```
Thêm `Order.CustomerSegment` để báo cáo doanh thu theo phân khúc.

> 📌 **Đồng bộ với `Invoice.Type`**: ERD DFD §8 đang định nghĩa `Invoice.Type ∈ {Retail, Wholesale, FullTruck}` — KHÔNG khớp với enum trên. Cần thống nhất: hoặc dùng chung `CustomerSegment` cho cả Order & Invoice, hoặc tách 2 enum nhưng map rõ ràng (vd: `Lot/MixedLoad → Wholesale`).

### 🟢 GAP 8 — Workflow xuất Hóa đơn + BBGH tự động
**Hiện trạng:** Chưa có domain event để trigger sinh hóa đơn khi `Order.Status = Completed`.
**Đề xuất:** Khi `Package.ExitWarehouse` → emit `InvoiceShouldBeIssuedEvent` → handler tạo Invoice & POD.

### 🟡 GAP 9 — `Agency.PaymentTermDays` & `Order.InspectionFee` thiếu trong schema
**Hiện trạng:**
- UC-05 step 7 dùng `Agency.PaymentTermDays` để tính `Invoice.DueDate` — nhưng [Agency.cs](../crossship-core/src/OrderManagement.Domain/Entities/Agency.cs) chưa có field này.
- Công thức §2.1 ghi "Phí kiểm định = (nhập tay)" — nhưng Order entity chưa có field tương ứng.

**Đề xuất:**
```csharp
// Agency.cs
public int PaymentTermDays { get; private set; } = 15;

// Order.cs
public decimal InspectionFee { get; private set; }  // Phí kiểm định chuyên ngành (manual input)
```

### 🟡 GAP 10 — Cước nội địa VN hardcoded
**Hiện trạng:** Công thức §2.1 dùng hằng số `5.000 VND/kg` và `500.000 VND/m³` — không có entity nào lưu.
**Đề xuất:** Thêm vào `TransportPricing` value object 2 field `DomesticPricePerKg`, `DomesticPricePerBlock`, hoặc tạo `DomesticPricing` config riêng theo Agency.

### 🟡 GAP 11 — Chi phí nội bộ (Overhead) cho P&L
**Hiện trạng:** UC-08 (P&L) cần `InternalCost = lương/văn phòng allocate per batch` — không có entity nào lưu chi phí nội bộ + allocation rule.
**Đề xuất:**
```csharp
public class OverheadCost : BaseEntity<int> {
    public DateOnly PeriodMonth { get; private set; }
    public OverheadType Type { get; private set; }  // Salary | Office | Marketing | Other
    public decimal Amount { get; private set; }
    public AllocationKey AllocationKey { get; private set; } // PerKg | PerM3 | PerOrder | PerBatch
}
```
Cần Workshop chốt allocation rule (xem Q9 mới).

---

## 5. RÀNG BUỘC NGHIỆP VỤ (Business Constraints)

| # | Rule | Trigger | Hành động |
|---|---|---|---|
| BR-01 | Khách DTĐ/TMĐT **không** tính Thuế NK | Khi `TransportType ∈ {Ecommerce, UnOfficialBorderTrade}` | `Invoice.ImportTax = 0` |
| BR-02 | Khách CN/TMĐT-VAT **bắt buộc** có HS Code + ChinaTrackingNumber | Tạo Order | Validate trước khi save |
| BR-03 | Cước VC tính `MAX(KG×đg_kg, M3×đg_m3)` | Tính `Order.TotalCost` | Service `FreightCalculator` |
| BR-04 | Phí giao hàng: ≥200kg hoặc <20kg → free | Tạo `DeliveryStop` | Áp dụng trong `RouteCostService` |
| BR-05 | Phí ủy thác NK 1% tính trên **giá CIF** (Tiền hàng + Cước Trung-Việt) | Tính Invoice | Hằng số `TaxRateConfig.TrustFee = 0.01` |
| BR-06 | VAT 8% tính trên `(Subtotal + Freight + TrustFee + Inspection + ImportTax)` | Tính Invoice | Theo Luật Thuế VN |
| BR-07 | Cảnh báo công nợ quá hạn khi `Invoice.DueDate < today AND PaymentStatus ≠ Paid` | Cron daily | Push notification + báo cáo |
| BR-08 | Mã đại lý gắn với mã VĐ TQ → tổng hợp doanh thu theo `AgencyId × BatchId × Period` | Query report | Đã có `AgencyId` ở `Order/Batch` |

---

## 6. USE CASES CẦN BỔ SUNG

| ID | Use Case | Actor | Output | Ưu tiên |
|---|---|---|---|---|
| UC-01 | Quản lý định mức chi phí xe (CRUD) | Kế toán | `VehicleCostStandard` master data | 🔴 Cao |
| UC-02 | Cập nhật tỷ giá CNY/VND hàng ngày | Kế toán | `ExchangeRate` record | 🔴 Cao |
| UC-03 | Cấu hình tỉ lệ thuế (VAT/NK/UT) theo HS Code | Kế toán trưởng | `TaxRateConfig` | 🔴 Cao |
| UC-04 | Sinh hóa đơn từ Order (kèm Invoice Lines, thuế) | System auto | `Invoice` + PDF | 🔴 Cao |
| UC-05 | Ghi nhận thanh toán / cọc / hoàn tiền | Kế toán | Cập nhật `Invoice.PaymentStatus` | 🔴 Cao |
| UC-06 | Báo cáo lợi nhuận 1 xe TQ (P&L per Batch) | Quản lý | Excel/PDF: Revenue − Cost − Standard variance | 🟡 TB |
| UC-07 | Báo cáo doanh thu theo agency × period | Quản lý | Dashboard | 🟡 TB |
| UC-08 | Cảnh báo công nợ quá hạn | System cron | Email + notification | 🟡 TB |
| UC-09 | Đối soát chi phí thực tế vs định mức | Kế toán | Variance report | 🟢 Thấp |
| UC-10 | Phân loại khách (Retail/Lot/Mixed/FullTruck) | Sales/CSKH | Filter trong báo cáo doanh thu | 🟢 Thấp |

---

## 7. ĐỀ XUẤT LỘ TRÌNH (Phasing)

### Phase 1 — Foundation kế toán (Sprint 1-2)
1. **VehicleCostStandard** entity + Repository + CRUD endpoints
2. **ExchangeRate** entity + service tích hợp
3. **TaxRateConfig** entity + áp dụng vào `AdditionalPrice` calculator
4. Migration EF Core

### Phase 2 — Hóa đơn & Công nợ (Sprint 3-4)
5. **Invoice** + **InvoiceLine** entity + workflow sinh hóa đơn
6. **PaymentStatus** enum + lịch sử thanh toán (`PaymentTransaction`)
7. Domain event `InvoiceShouldBeIssuedEvent` khi `Order.Completed`

### Phase 3 — Báo cáo (Sprint 5)
8. **BatchCostBreakdown** entity (21 khoản chi phí thực tế)
9. Query `GetBatchProfitReport`
10. Báo cáo doanh thu theo agency × period × transport-type

### Phase 4 — Tự động hóa (Sprint 6)
11. Cron cảnh báo công nợ quá hạn
12. CustomerSegment phân loại + báo cáo
13. Đối soát variance định mức

---

## 8. NHỮNG LƯU Ý CẦN XÁC NHẬN VỚI STAKEHOLDER

> 📌 **8 câu hỏi gốc dưới đây + 4 câu hỏi mới từ review 2026-05-12 đã được gom vào file [`WORKSHOP-QUESTIONS.md`](WORKSHOP-QUESTIONS.md) để facilitate workshop.**
> Giữ lại bảng dưới làm reference.

| # | Câu hỏi | Vì sao quan trọng |
|---|---|---|
| Q1 | Phí ủy thác 1% tính trên **Tiền hàng** hay trên **giá CIF** (Tiền hàng + Cước)? | Excel ghi 1% nhưng không rõ base. Khác biệt hàng triệu VND. |
| Q2 | VAT 8% là tạm thời (giảm 2%) hay vĩnh viễn? Khi nào về 10%? | Quy định Nghị quyết 142/2024/QH15 hết hiệu lực 30/06/2026 — cần `TaxRateConfig` versioning. |
| Q3 | Hệ thống có lưu file hóa đơn điện tử (xml + pdf) không? | Theo NĐ 123/2020/NĐ-CP bắt buộc lưu 10 năm. |
| Q4 | Khi khách trả thiếu — ghi nhận `Outstanding` ở cấp Invoice hay cấp Order? | Ảnh hưởng tới cấu trúc DB và báo cáo công nợ. |
| Q5 | Tỷ giá CNY/VND cập nhật thủ công hay tích hợp API Vietcombank? | Quyết định scope Phase 1. |
| Q6 | Đại lý có được xem báo cáo doanh thu/lợi nhuận của chính mình không? | Ảnh hưởng phân quyền (Authorization). |
| Q7 | Khi xe TQ bị bể chuyến (CÔNG NỢ XẤU) — chi phí đã chi có hoàn không? | Logic nghiệp vụ huỷ chuyến. |
| Q8 | Excel có lỗi công thức ô T20 ở sheet "Mẫu thu khách" (tham chiếu sai → tổng 24 nghìn tỷ). Đây là **bản nháp** hay **bản đã duyệt**? | Xác nhận lại quy tắc tính thuế NK trước khi code. |

---

## 9. PHỤ LỤC — Dữ liệu mẫu trích từ Excel

### A. Mẫu hóa đơn Ký gửi (Sheet "Mẫu thu khách" — khối 1)
- **Số HĐ:** 198 | **Xe TQ:** FB5638 | **Ngày:** 26/03/2026
- **Tỷ giá** không áp dụng (khách DTĐ chỉ thu cước VND)
- **Đơn giá:** 15.000 VND/kg

| Mã VĐ | Tên hàng | KG | M³ | Thành tiền |
|---|---|---|---|---|
| BT-032601-1 | Quần áo (衣服) | 34.0 | 0.25 | 510.000 |
| BT-032605-1 | X19-9468 | 50.4 | 0.33 | 756.000 |
| BT-032604-1 | Phụ kiện (饰品) | 38.0 | 0.06 | 570.000 |
| BT-032603-1 | Quần áo | 44.4 | 0.22 | 666.000 |
| **TỔNG** | | **166.8** | **0.86** | **2.502.000** |

### B. Bảng công nợ nguyên lô (HT229 DTĐ) — Sheet "Mẫu thu khách" khối 3
- **Tổng kiện:** 2.222 | **KG:** 41.039,71 | **M³:** 162,49
- **Đơn giá M³:** 1.800.000 | **Thành tiền:** 292.473.360
- **Phí phát sinh:** 4.500.000 (giao hàng, lưu kho, bốc xếp)
- **TỔNG:** 296.973.360
- **Xe tham gia:** FB7179, FB3008, FB1261, FB5638
- **Trạng thái:** HOÀN THÀNH

---

## 10. ENTRY POINTS TRONG CODEBASE

Khi triển khai, các điểm chính cần chạm:

| File | Vai trò |
|---|---|
| [Order.cs:549 `CalculateTotalPrice`](../crossship-core/src/OrderManagement.Domain/Entities/Order.cs#L549) | Đang thiếu logic tính theo BR-03 (MAX KG/M³). Cần refactor. |
| [AdditionalPrice.cs](../crossship-core/src/OrderManagement.Domain/ValueObjects/AdditionalPrice.cs) | Đổi từ số tiền sang `(Rate, Amount)` để truy nguyên cách tính. |
| [TransportPricing.cs](../crossship-core/src/OrderManagement.Domain/ValueObjects/TransportPricing.cs) | Tham chiếu để bổ sung `PricePerBlock` cho Ecommerce nếu cần. |
| [VehicleType.cs](../crossship-core/src/OrderManagement.Domain/Entities/VehicleType.cs) | Phải gắn với `VehicleCostStandard` collection. |
| [DeliveryCostReport.cs](../crossship-core/src/OrderManagement.Domain/Entities/DeliveryCostReport.cs) | Thay bằng `BatchCostBreakdown` 21 dòng chi tiết. |
| [Features/Reports/](../crossship-core/src/OrderManagement.Application/Features/Reports/) | Bổ sung `GetBatchProfitReport`, `GetOutstandingReport`. |
| [Features/Orders/Strategies/](../crossship-core/src/OrderManagement.Application/Features/Orders/Strategies/) | ⚠️ **Lưu ý**: Folder này chứa `ITransportTypeExcelProcessor` — chỉ là **Excel export strategy**, KHÔNG phải pricing/tax strategy. Pricing/Tax logic phải đặt ở **Domain Service mới** (đề xuất: `FreightCalculator`, `TaxCalculator`, `InvoiceComposer` trong `OrderManagement.Domain/Services/`). |
| [Features/Orders/Strategies/](../crossship-core/src/OrderManagement.Application/Features/Orders/Strategies/) (mở rộng) | Khi thêm export Excel cho CN/TMĐT-VAT → thêm `OfficialBorderTradeExcelProcessor` (chỉ export, không tính lại thuế). |

---

## 11. CODE-BASELINE (snapshot 2026-05-12)

Để 6 tháng sau review không lẫn version, ghi nhận **state code tại thời điểm soạn tài liệu**:

### 11.1. Entities đã có trong `OrderManagement.Domain/Entities/`
`Agency`, `Batch`, `Contract`, `ContractItem`, `CustomerFk`, `DeliveryTripCostReport` (file name `DeliveryCostReport.cs`), `DeliveryStop`, `DeliveryTrip`, `DeliveryTripCostDetail`, `HsCodeCriteria`, `HsCodeMaster`, `LocaleResourceConfig`, `Order`, `OrderImage`, `OrderItem`, `OrderItemHsCode`, `OrderVerification`, `Package`, `PackingRule`, `Partner`, `ProductCategory`, `RefreshToken`, `Role`, `RouteCost`, `SenderFk`, `StoredDomainEvent`, `TrademarkVerification`, `User`, `VehicleType`, `Warehouse`.

### 11.2. Enums đã có
`BatchStatus`, `ChinaTrackingStatusCode`, `Common (StatusEnum)`, `DomesticShippingRouteType`, `LocaleResourceEnum`, `OrderStatus`, `PackageStatus`, `PackageType`, `PartnerType`, `RouteType`, `TransportType`, `TripStatus`, `UserType`, `WarehouseType`.

### 11.3. Value Objects đã có
`Address`, `AdditionalPrice`, `ContractParty`, `Customer`, `Dimension`, `ProductSpecification`, `Sender`, `ShipperInfo`, `TransportPricing`.

### 11.4. Entities **CẦN THÊM MỚI** (Phase 1-3)
- `Invoice`, `InvoiceLine`
- `PaymentTransaction`
- `ExchangeRate`
- `TaxRateConfig`
- `VehicleCostStandard`
- `BatchCostBreakdown`
- `OverheadCost` (Phase 3)

### 11.5. Enums **CẦN THÊM MỚI**
- `PaymentStatus` (Unpaid/PartiallyPaid/Paid/Overdue/BadDebt)
- `PaymentType` (Deposit/Payment/Refund)
- `InvoiceType` (Retail/Wholesale/FullTruck/Adjustment/Replacement)
- `CustomerSegment` (Retail/Lot/MixedLoad/FullTruck)
- `CostItemCode` (21 giá trị)
- `CurrencyCode` (VND/CNY/USD)
- `CostSide` (TrungQuoc/VietNam)
- `TaxKind` (VAT/ImportTax/TrustFee)
- `OverheadType`, `AllocationKey` (Phase 3)

### 11.6. Domain Services **CẦN THÊM MỚI**
- `FreightCalculator` — implement BR-03 (MAX KG/M³)
- `TaxCalculator` — VAT, NK, UT theo TaxRateConfig + snapshot
- `InvoiceComposer` — sinh Invoice từ Order + snapshot
- `PaymentStatusEvaluator` — recalc status sau mỗi PaymentTransaction
- `BatchPnLCalculator` — Query P&L 1 xe

---

> **Trạng thái tài liệu:** v1.1 — Draft đã sửa P0/P1 issues từ review 2026-05-12
> **Next step:** Workshop với Kế toán trưởng + Tech Lead theo `WORKSHOP-QUESTIONS.md`, sau đó chốt scope Phase 1.
