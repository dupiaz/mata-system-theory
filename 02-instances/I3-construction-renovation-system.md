# I3 — Instance: Hệ Thống Xây Dựng / Cải Tạo Nhà
### *MATA Framework áp dụng cho Construction & Renovation Systems*

---

> **Liên kết thực tế**: Instance này kết nối trực tiếp với dự án [Quy Trình Cải Tạo Nhà Cấp 4](https://github.com/dupiaz/quy-trinh-cai-tao-nha-cap-4) — một hệ thống tài liệu vận hành cải tạo nhà cấp 4 tại Thanh Hóa, được xây dựng theo Methodology Stack 5 tầng.

---

## 1. Domain Definition

| Field | Value |
|-------|-------|
| **Tên miền** | Hệ thống Xây dựng / Cải tạo nhà (Construction & Renovation System) |
| **Mô tả** | Hệ thống nhân tạo gồm vật liệu, kết cấu, hệ thống kỹ thuật (điện, nước, mái) và quy trình thi công, phối hợp để tạo ra không gian sống đáp ứng yêu cầu an toàn, công năng và thẩm mỹ |
| **Boulding Level** | Level 1–3: Framework (kết cấu tĩnh) → Clockwork (hệ thống vận hành cơ khí đơn giản như điện/nước) → Control (feedback: nghiệm thu → sửa → kiểm tra lại) |
| **Stakeholders chính** | Chủ nhà (Customer), Kỹ thuật viên khảo sát (KTV), Quản lý dự án (QL), Nhà thầu thi công, Thầu phụ chuyên môn, Nhà cung cấp vật liệu, Cơ quan quản lý xây dựng |

### Đặc thù miền — Cải tạo vs Xây mới

| Aspect | Xây mới (New Build) | Cải tạo (Renovation) |
|--------|---------------------|----------------------|
| Trạng thái khởi đầu | Đất trống (greenfield) | System A (legacy) đang hoạt động |
| Tương đương SW | New project | Refactoring legacy system |
| Yêu cầu đặc biệt | Thiết kế từ đầu | Khảo sát hiện trạng + Migration plan A→B |
| Rủi ro chính | Lỗi thiết kế | Phát hiện vấn đề ẩn khi tháo dỡ |
| MATA phase nhấn mạnh | DESCRIBE + BUILD | IDEATE (khảo sát) + EVOLVE (nâng cấp) |

> **Dự án thực tế**: Cải tạo nhà cấp 4 Thanh Hóa áp dụng mô hình **System A → System B** — nhà cũ (Legacy System) được refactoring thành nhà mới (Target System) qua quy trình 11 giai đoạn có kiểm soát.

---

## 2. Ontology — Ngôi nhà gồm những gì?

### 2.1. Subsystems / Components — 9 Hạng Mục

| # | Tên thành phần | Quan hệ | Mô tả | Dependency |
|---|---------------|---------|-------|------------|
| 1 | **Móng** | ① Composition | Nền tảng chịu lực toàn bộ công trình | Nền đất |
| 2 | **Kết cấu** (Khung, Cột, Dầm) | ① Composition | Khung chịu lực chính — xương sống ngôi nhà | Móng |
| 3 | **Mái** (Kèo, xà gồ, tôn/ngói) | ① Composition | Bảo vệ khỏi mưa, nắng, bão | Kết cấu |
| 4 | **Tường** | ① Composition | Bao che, phân chia không gian | Kết cấu |
| 5 | **Sàn / Nền** | ① Composition | Mặt bằng sử dụng | Móng, Kết cấu |
| 6 | **Cửa** (Cửa đi, cửa sổ) | ① Composition | Đóng/mở, lấy sáng, thông gió | Tường |
| 7 | **Hệ thống Điện** | ① Composition | Cấp nguồn, chiếu sáng, ổ cắm, ELCB | Tường, Mái (luồn dây) |
| 8 | **Hệ thống Nước** | ① Composition | Cấp nước sạch, thoát nước thải | Sàn, Tường |
| 9 | **Hoàn thiện** (Sơn, trần, trang trí) | ① Composition | Thẩm mỹ, bảo vệ bề mặt | Tường, Sàn, Cửa |

### Dependency Graph

```mermaid
graph TD
    A[Nền đất] --> M[① Móng]
    M --> KC[② Kết cấu]
    KC --> MA[③ Mái]
    KC --> TU[④ Tường]
    M --> SN[⑤ Sàn/Nền]
    KC --> SN
    TU --> CU[⑥ Cửa]
    TU --> DD[⑦ Điện]
    MA --> DD
    SN --> NU[⑧ Nước]
    TU --> NU
    TU --> HT[⑨ Hoàn thiện]
    SN --> HT
    CU --> HT

    style M fill:#e74c3c,color:#fff
    style KC fill:#e74c3c,color:#fff
    style MA fill:#e67e22,color:#fff
    style DD fill:#f1c40f,color:#000
    style NU fill:#3498db,color:#fff
    style HT fill:#2ecc71,color:#fff
```

> **Quy tắc Dependency**: Thi công theo trình tự dependency — **Móng → Kết cấu → Mái/Tường → Điện/Nước → Hoàn thiện**. Vi phạm trình tự = rework = lãng phí (xem Anti-Pattern AP-06 trong F5).

### 2.2. External Dependencies

| # | Dependency | Quan hệ | Mô tả |
|---|-----------|---------|-------|
| 1 | Nhà cung cấp vật liệu | ⑤ Dependency | Thép, xi măng, tôn, gạch, điện/nước → chất lượng VL ảnh hưởng trực tiếp |
| 2 | Lưới điện quốc gia (EVN) | ⑤ Dependency | Nguồn điện → mất điện = nhà mất chức năng chiếu sáng |
| 3 | Hạ tầng cấp thoát nước | ⑤ Dependency | Đấu nối nước sạch/thải |
| 4 | Cơ quan quản lý xây dựng | ⑤ Dependency | Giấy phép, quy chuẩn TCVN/QCVN |
| 5 | Nhà thầu phụ chuyên môn | ② Aggregation | Thợ điện, thợ nước, thợ mái — có thể tách ra, dùng cho nhiều dự án |
| 6 | Chủ nhà (Customer) | ④ Peer Interaction | Tương tác 2 chiều: yêu cầu → phản hồi → nghiệm thu |
| 7 | Hàng xóm / Cộng đồng | ④ Peer Interaction | Ảnh hưởng tiếng ồn, bụi, đường đi |
| 8 | Thời tiết / Khí hậu | ⑤ Dependency | Mưa bão Thanh Hóa → ảnh hưởng tiến độ + thiết kế kèo chống bão |

---

## 3. Epistemology — Biết bằng cách nào?

| Câu hỏi | Phương pháp | Tham chiếu dự án thực |
|---------|-------------|----------------------|
| Thu thập thông tin? | Khảo sát hiện trường: đo đạc 9 hạng mục + ảnh chụp + phỏng vấn chủ nhà | [KT-001: Form Khảo sát](https://github.com/dupiaz/quy-trinh-cai-tao-nha-cap-4/tree/main/G03-khao-sat) |
| Đánh giá hệ thống hoạt động tốt? | Nghiệm thu từng hạng mục: checklist kỹ thuật + ảnh before/after + biên bản | [NT-002: Nghiệm thu ẩn](https://github.com/dupiaz/quy-trinh-cai-tao-nha-cap-4/tree/main/G08-thi-cong), [G09: Nghiệm thu](https://github.com/dupiaz/quy-trinh-cai-tao-nha-cap-4/tree/main/G09-nghiem-thu) |
| Phát hiện vấn đề? | Nhật ký thi công hàng ngày + kiểm tra hidden works TRƯỚC khi đậy/che | [TC-002: Nhật ký thi công](https://github.com/dupiaz/quy-trinh-cai-tao-nha-cap-4/tree/main/G08-thi-cong) |
| Đánh giá chất lượng tổng thể? | Snag List (Danh sách lỗi) + Mockup Case stress test | [G09: Snag List](https://github.com/dupiaz/quy-trinh-cai-tao-nha-cap-4/tree/main/G09-nghiem-thu), [Mockup Cases](https://github.com/dupiaz/quy-trinh-cai-tao-nha-cap-4/tree/main/mockup) |

> **Nguyên tắc Epistemology**: KTV **phải đến hiện trường** — không thể lập phương án từ xa. Dữ liệu khảo sát phải có **con số** (kích thước, số lượng, mức độ hư hỏng) + **ảnh bằng chứng** — không chỉ mô tả chung.

---

## 4. Axiology — Cái gì quan trọng nhất?

| Rank | Giá trị | Giải thích | Ví dụ cụ thể |
|------|---------|------------|--------------|
| 1 | **An toàn tính mạng** | Kết cấu chịu lực, điện an toàn, chống bão | Không bao giờ tiết kiệm kèo chống bão, luôn lắp ELCB |
| 2 | **Chi phí hợp lý** | Phù hợp ngân sách KH, phân giai đoạn được | PA-A/B/C cho mọi dự án, không ép gói đắt |
| 3 | **Độ bền lâu dài** | Giải pháp phải bền ≥ 10 năm | Không dùng vật liệu tạm cho hạng mục cốt lõi |
| 4 | **Thẩm mỹ** | Đẹp, gọn, sạch sẽ | Chỉ tối ưu thẩm mỹ SAU KHI 1-2-3 đã đảm bảo |

> **Nguồn**: Trực tiếp từ [A0-methodology-stack.md §4.3 Axiology](https://github.com/dupiaz/quy-trinh-cai-tao-nha-cap-4/blob/main/00-research/A0-methodology-stack.md) — axiom ở Tầng 1 của Methodology Stack.

---

## 5. Áp Dụng 3 Tính Chất (Trụ 2)

### 5.1. Tĩnh — Cấu trúc (C4 Zoom Levels)

| C4 Level | Construction / Renovation System |
|----------|----------------------------------|
| **L1 Context** | Ngôi nhà + Chủ nhà + Nhà cung cấp VL + Hạ tầng (điện/nước) + Cơ quan quản lý + Hàng xóm |
| **L2 Container** | 3 khu vực chức năng: Khu sinh hoạt (phòng khách, phòng ngủ) · Khu phụ trợ (bếp, WC) · Khu kỹ thuật (điện, nước, mái) |
| **L3 Component** | 9 hệ thống kỹ thuật: Móng, Kết cấu, Mái, Tường, Sàn, Cửa, Điện, Nước, Hoàn thiện |
| **L4 Code** | Chi tiết thi công: spec vật liệu (thép Φ12, xi măng PC40), kỹ thuật (neo vít J, giằng mái chéo), checklist nghiệm thu |

**Diagram mẫu — L1 Context:**
```mermaid
graph TB
    Owner["👤 Chủ nhà<br/>(Customer)"] --> House["🏠 Ngôi Nhà<br/>(System)"]
    NCC["📦 NCC Vật liệu<br/>(Supplier)"] --> House
    EVN["⚡ Lưới điện EVN<br/>(Dependency)"] --> House
    Water["💧 Hạ tầng nước<br/>(Dependency)"] --> House
    GOV["⚖️ Cơ quan QLXD<br/>(Regulator)"] -.-> House
    Neighbor["🏘️ Hàng xóm<br/>(Peer)"] <-.-> House
    Weather["🌧️ Thời tiết<br/>(Environment)"] -.-> House
    
    Contractor["👷 Nhà thầu<br/>(Builder/Creator)"] ==>|"Genesis ⑥"| House
```

### 5.2. Động — Hành vi

Các luồng tương tác chính bên trong hệ thống:

| # | Luồng | Trigger | Components involved | Kết quả |
|---|-------|---------|--------------------|------------|
| 1 | **Quy trình cải tạo** (E2E) | Chủ nhà liên hệ | Lead → KTV → QL → Thầu → KH | Nhà hoàn thiện (System B) |
| 2 | **Thi công hạng mục** | Lệnh thi công | Thầu phụ → Vật liệu → Thi công → Nghiệm thu | Hạng mục hoàn thành |
| 3 | **Nghiệm thu ẩn** | Hoàn thành hidden works | Thầu → KTV → Chụp ảnh → Đậy/che | Bằng chứng chất lượng |
| 4 | **Xử lý sự cố** | Phát hiện lỗi/vấn đề | Thầu → QL → Quyết định → Sửa → Kiểm tra lại | Lỗi khắc phục |

**Sequence Diagram mẫu — Quy trình thi công 1 hạng mục:**
```mermaid
sequenceDiagram
    participant QL as Quản lý
    participant TP as Thầu phụ
    participant NCC as NCC Vật liệu
    participant KTV as KTV Nghiệm thu
    participant KH as Chủ nhà

    QL->>TP: Lệnh thi công hạng mục X
    TP->>NCC: Đặt vật liệu theo spec
    NCC-->>TP: Giao vật liệu
    TP->>TP: Thi công theo bản vẽ
    TP->>KTV: Báo hoàn thành (trước khi đậy/che)
    KTV->>KTV: Kiểm tra + chụp ảnh
    
    alt Đạt yêu cầu
        KTV-->>QL: Nghiệm thu ✅
        QL->>KH: Báo cáo tiến độ
        KH-->>QL: Xác nhận
    else Không đạt
        KTV-->>TP: Snag List (danh sách lỗi)
        TP->>TP: Sửa chữa
        TP->>KTV: Kiểm tra lại
        KTV-->>QL: Nghiệm thu ✅
    end
    
    Note over QL,KH: Gate: Nghiệm thu hạng mục
```

### 5.3. Giao diện ngoài — SIPOC

| SIPOC | Construction / Renovation System |
|-------|----------------------------------|
| **Supplier** | NCC vật liệu (thép, xi măng, tôn, gạch), Thầu phụ chuyên môn (thợ điện/nước/mái), EVN, Hạ tầng nước |
| **Input** | Vật liệu xây dựng, Bản vẽ thiết kế, Ngân sách, Giấy phép, Yêu cầu chủ nhà, Dữ liệu khảo sát |
| **Process** | Khảo sát → Lập PA → Báo giá → Ký HĐ → Chuẩn bị → Thi công → Nghiệm thu → Bàn giao → Bảo hành |
| **Output** | Công trình hoàn thiện (System B), Hồ sơ hoàn công, Sổ bảo hành, Bản vẽ hoàn công (as-built) |
| **Customer** | Chủ nhà, Gia đình chủ nhà, Cơ quan quản lý (nhận hồ sơ) |

---

## 6. Áp Dụng 6 Giai Đoạn (Trụ 3)

### Mapping G01-G11 → 6 MATA Phases

| # | MATA Phase | G-stages tương ứng | Artifacts cải tạo nhà | Quan hệ kích hoạt |
|---|-----------|--------------------|-----------------------|-------------------|
| ① | **IDEATE** | G01 Tìm Lead, G02 Tiếp cận, G03 Khảo sát | Brief chủ nhà, Script tư vấn 5 câu hỏi, Form KT-001, Ảnh hiện trạng | ⑤ Dependency |
| ② | **DESCRIBE** | G04 Lập phương án, G05 Báo giá | PA-A/B/C, Bản vẽ thiết kế, Dự toán chi tiết, Neo giá | ① Composition, ⑦ Realization |
| ③ | **BUILD** | G06 Ký HĐ, G07 Chuẩn bị, G08 Thi công | Hợp đồng, TC-001 Tập kết VT, TC-002 Nhật ký TC, NT-002 Nghiệm thu ẩn | ⑥ Genesis, ① Composition |
| ④ | **RUN** | G09 Nghiệm thu, G10 Bàn giao | Snag List, Biên bản bàn giao, Sổ bảo hành, Thanh toán đợt cuối | ④ Peer Interaction |
| ⑤ | **EVOLVE** | G11 Bảo hành → (Cải tạo tiếp) | Ticket bảo hành, Phản hồi KH, Đề xuất nâng cấp giai đoạn 2 | ③ Generalization |
| ⑥ | **RETIRE** | (Phá dỡ toàn bộ) | Biên bản phá dỡ, Thu hồi VL tái sử dụng, Xử lý phế thải | ② Aggregation (dismantle) |

### Construction Lifecycle — Sequence Diagram

```mermaid
sequenceDiagram
    participant KH as Chủ nhà
    participant KTV as KTV
    participant QL as Quản lý
    participant TH as Nhà thầu
    participant NCC as NCC Vật liệu

    Note over KH,NCC: ① IDEATE (G01-G03)
    KH->>QL: Liên hệ (Lead)
    QL->>KH: Sàng lọc 5 câu hỏi
    QL->>KTV: Cử đi khảo sát
    KTV->>KTV: Đo đạc 9 hạng mục (KT-001)
    KTV-->>QL: Báo cáo hiện trạng System A

    Note over KH,NCC: ② DESCRIBE (G04-G05)
    QL->>QL: Lập 3 phương án (PA-A/B/C)
    QL->>KH: Trình bày + Neo giá
    KH-->>QL: Chọn PA-B ✅

    Note over KH,NCC: ③ BUILD (G06-G08)
    KH->>QL: Ký hợp đồng + Cọc 30%
    QL->>NCC: Đặt vật liệu (TC-001)
    NCC-->>TH: Giao vật liệu
    TH->>TH: Thi công 9 hạng mục (theo dependency order)
    TH->>KTV: Nghiệm thu ẩn (NT-002)
    KTV-->>QL: Chất lượng ✅

    Note over KH,NCC: ④ RUN (G09-G10)
    QL->>KH: Nghiệm thu tổng (Snag List)
    KH->>KH: Kiểm tra + Phản hồi
    KH->>QL: Thanh toán đợt cuối
    QL->>KH: Bàn giao + Sổ bảo hành

    Note over KH,NCC: ⑤ EVOLVE (G11+)
    KH->>QL: Phản hồi sử dụng
    QL->>QL: Đề xuất nâng cấp Phase 2
```

---

## 7. Cross-Domain Insights (Trụ 4)

Patterns từ Software và Enterprise áp dụng cho Construction:

| Pattern | Từ miền | Cách áp dụng cho Construction | Kết quả |
|---------|---------|-------------------------------|---------|
| **Circuit Breaker** (P-B02) | Electrical Eng → SW | MCB/ELCB ngắt mạch khi quá tải, bảo vệ người dùng | An toàn điện — giá trị #1 trong Axiology |
| **Layered Architecture** (P-S04) | SW | Móng → Kết cấu → Hạ tầng KT → Hoàn thiện — thi công theo tầng, mỗi tầng chỉ giao tiếp tầng kề | Đúng dependency order, giảm rework |
| **Factory Pattern** (P-C01) | SW/GoF | Nhà thầu chính nêu spec, thầu phụ tìm vật liệu phù hợp — client không biết concrete implementation | Flexibility, swap vendor dễ |
| **Feedback Loop** (P-B03) | Cybernetics | Nghiệm thu → Sửa lỗi → Nghiệm thu lại (PDCA cho mỗi hạng mục) | Quality assurance liên tục |
| **Version Control** (P-G04) | SW/Git | Bản vẽ hoàn công (as-built) = "commit" sau khi xây xong, diff giữa bản thiết kế và thực tế | Audit trail, knowledge retention |
| **SRP** (P-S01) | SW/SOLID | Mỗi hệ thống KT (điện/nước/kết cấu) thiết kế và thi công độc lập bởi thầu phụ chuyên môn | Chuyên môn hóa, giảm lỗi chéo |
| **Bounded Context** (P-S03) | SW/DDD | Mỗi tổ thầu phụ quản lý 1 khu vực thi công riêng, có "ngôn ngữ" và checklist riêng | Giảm conflict giữa các tổ |
| **Template Method** (P-C02) | SW/GoF | SOP thi công chuẩn (skeleton) với chỗ linh hoạt theo hiện trường cụ thể | Chuẩn hóa + linh hoạt |
| **Dependency Injection** (P-G03) | SW/SOLID | Spec vật liệu theo TCVN (interface), không chỉ định brand cụ thể → swap vendor dễ | Giảm vendor lock-in |
| **Unit Testing** | SW | Kiểm tra từng hạng mục riêng lẻ (unit) trước khi nghiệm thu tổng thể (integration) | Defect localization sớm |

### Patterns từ Construction ngược về Software/Enterprise

| Pattern Construction | → Software | → Enterprise |
|---------------------|-----------|--------------|
| **As-Built Drawing** | Docstring/README cập nhật sau deploy | SOPs cập nhật sau pilot |
| **Hidden Works Inspection** | Code review trước merge (kiểm tra "phần ẩn" trước khi đậy) | Internal audit trước go-live |
| **Phân giai đoạn thi công** | Feature flags, phased rollout | Pilot → Regional → National rollout |
| **Neo giá 3 phương án** | Pricing tiers (Free/Pro/Enterprise) | Gói dịch vụ A/B/C cho KH |
| **Dependency-ordered build** | Build order in monorepo (topo sort) | Training sequence: leaders first, then teams |

---

## 8. Chứng Minh: Methodology Stack 5 Tầng = MATA Instance

> **Tuyên bố**: Toàn bộ hệ thống tài liệu [quy-trinh-cai-tao-nha-cap-4](https://github.com/dupiaz/quy-trinh-cai-tao-nha-cap-4) chính là một **MATA Instance đã được hiện thực hóa (Realization ⑦)** — với Methodology Stack 5 tầng là cấu trúc vận hành cụ thể.

### 8.1. Mapping chi tiết

```
MATA Framework (Generator / Class)
    │
    ├── I1: Software System Instance
    ├── I2: Enterprise System Instance
    └── I3: Construction/Renovation Instance ← THIS FILE
         │
         └── Realization (⑦):
              quy-trinh-cai-tao-nha-cap-4/
              = Methodology Stack 5 tầng
              = MATA Instance hiện thực hóa
```

| Methodology Stack | MATA Equivalent | Mapping | Evidence |
|-------------------|-----------------|---------|----------|
| **Tầng 0: Paradigm** (Systems Thinking) | **F0: Paradigm** | **Giống hệt** — cùng axiom "thế giới là hệ thống" | A0 §3.1 ≡ F0 §1 |
| **Tầng 1: Assumptions** (Ontology + Epistemology + Axiology) | **I3: §2+§3+§4** | Tầng 1 = **domain-specific instantiation** của Paradigm cho miền cải tạo | A0 §4 ≡ I3 §2-4 |
| **Tầng 2: Process Design** (Value Chain → SIPOC → CJM) | **Trụ 3: Lifecycle** (6 Giai đoạn) | 11 giai đoạn = MATA lifecycle cho miền cải tạo (chi tiết hơn vì domain-specific) | D1/D2/D3 ≡ I3 §6 |
| **Tầng 3: PDDM** (Map-First → Generate → Validate) | **Trụ 2 × Trụ 3** | PDDM = phương pháp tạo artifacts ở giai đoạn DESCRIBE → BUILD | PDDM ≈ Ma Trận 3D |
| **Tầng 4: Artifacts** (Templates, Diagrams, SOPs) | **Output của BUILD phase** | Artifacts = sản phẩm cuối của lifecycle | G01-G11 files |

### 8.2. Tại sao mapping này hợp lệ?

1. **Cùng Paradigm gốc**: Cả MATA (F0) và Methodology Stack (Tầng 0) đều tuyên bố Systems Thinking là axiom
2. **Cùng cấu trúc phân tầng**: 5 tầng Methodology Stack map chính xác vào 4 trụ cột MATA + lifecycle
3. **Coherence principle giống hệt**: Cả hai đều yêu cầu "mọi tầng/trụ phải nhất quán với paradigm"
4. **Realization relationship**: `quy-trinh-cai-tao-nha-cap-4` hiện thực hóa I3 — giống như `StripePayment` hiện thực hóa `IPaymentGateway`

### 8.3. Hệ quả

- MATA là **Class** → Methodology Stack là **Instance** 
- Muốn tạo hệ thống tài liệu cho miền mới? → Dùng MATA (I0 Template) → sinh ra Methodology Stack mới cho miền đó
- Đây chính là quan hệ **Genesis (⑥)**: MATA sinh ra Methodology Stack instances

---

## 9. VSM Mapping — 5 Subsystems của Dự Án Cải Tạo

| VSM System | Chức năng | Hiện thực trong Dự án Cải Tạo |
|-----------|----------|-------------------------------|
| **S1 — Operations** | Produce value | Các tổ thầu phụ thi công 9 hạng mục (thợ xây, thợ điện, thợ nước) |
| **S2 — Coordination** | Prevent conflict | Quản lý (QL): phối hợp lịch thi công, tránh 2 tổ đụng nhau |
| **S3 — Control** | Monitor present | KTV: nghiệm thu hạng mục, nhật ký thi công, Snag List |
| **S4 — Intelligence** | Scan future | Khảo sát thị trường VL, dự đoán giá biến động, chuẩn bị cho Phase 2 |
| **S5 — Policy** | Maintain identity | Founder/QL: Axiology (An toàn > Chi phí > Thẩm mỹ), phong cách làm việc, thương hiệu |

### VSM Diagram

```mermaid
graph TB
    subgraph Project["Dự Án Cải Tạo (Viable System)"]
        S5["S5 — Policy<br/>Founder / QL<br/>An toàn > Chi phí > Thẩm mỹ"]
        S4["S4 — Intelligence<br/>Market Research<br/>Giá VL, xu hướng, Phase 2"]
        S3["S3 — Control<br/>KTV<br/>Nghiệm thu, Snag List"]
        S2["S2 — Coordination<br/>QL / Lịch TC<br/>Phối hợp tổ thầu"]
        
        subgraph S1["S1 — Operations"]
            T1["Tổ Kết cấu<br/>(Móng, Cột, Dầm)"]
            T2["Tổ Mái<br/>(Kèo, Tôn)"]
            T3["Tổ Điện/Nước"]
            T4["Tổ Hoàn thiện<br/>(Sơn, Trần)"]
        end
    end
    
    ENV["🌍 Môi trường<br/>(KH, NCC, Thời tiết, Pháp lý)"]
    
    S5 --> S4
    S5 --> S3
    S4 -.->|"Strategy"| S3
    S3 --> S2
    S3 --> S1
    S2 --> T1
    S2 --> T2
    S2 --> T3
    S2 --> T4
    S4 -.->|"Scan"| ENV
    S1 -.->|"Output"| ENV
    ENV -.->|"Feedback"| S4
```

---

## 10. So Sánh Song Song: Construction vs Software vs Enterprise

| Khía cạnh | 🏗️ Construction | 💻 Software | 🏢 Enterprise |
|-----------|-----------------|------------|---------------|
| **Component** | Hạng mục KT (điện, nước, kết cấu) | Service, Module | Phòng ban, Team |
| **Interface** | Bản vẽ kỹ thuật, spec vật liệu (TCVN) | API Contract (OpenAPI) | SLA, MOU |
| **Boundary** | Ranh giới đất, phạm vi thi công | Bounded Context | Pháp nhân, P&L |
| **Deploy** | Bàn giao công trình | Deploy to production | Khai trương |
| **Monitor** | Nhật ký TC, nghiệm thu, camera | Grafana/Prometheus | KPI Dashboard |
| **Rollback** | Tháo dỡ phần lỗi, làm lại | Git revert | Thu hồi quyết định |
| **Refactor** | Cải tạo, nâng cấp | Code refactoring | Tái cơ cấu |
| **Retire** | Phá dỡ → Thu hồi VL | EOL → Data migration | Giải thể → Thanh lý |
| **Version** | Bản vẽ hoàn công vs thiết kế | App v2, API v3 | Policy v2 |
| **Testing** | Kiểm tra VL, nghiệm thu hạng mục | Unit/Integration/E2E | Pilot, Audit |
| **Dependency** | NCC vật liệu, EVN, hạ tầng nước | npm, External API | Nhà cung cấp |
| **Creator → Product** | Quy trình TC → Ngôi nhà | CI/CD → Application | Founder → Company |
| **Legacy System** | Nhà cũ (System A) | Legacy codebase | Tổ chức cũ |
| **Migration** | Cải tạo A → B | Database migration | Digital transformation |

---

*Instance v1.0 | MATA Framework | Session 02*
*→ Quay lại: [README.md](../README.md) · [Template](I0-instance-template.md) · [So sánh Software](I1-software-system.md) · [So sánh Enterprise](I2-enterprise-system.md)*
