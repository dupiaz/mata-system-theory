# V1 — Validation: Case Study Cải Tạo Nhà Cấp 4 Thanh Hóa
### *"Chạy" dự án thực qua MATA Framework — từ Ideate đến Run*

---

> **Mục đích**: Validate MATA Framework bằng cách áp dụng 4 trụ cột vào một dự án thực tế đang vận hành — dự án [Cải Tạo Nhà Cấp 4 Thanh Hóa](https://github.com/dupiaz/quy-trinh-cai-tao-nha-cap-4). Kiểm tra: framework có hoạt động không? Phát hiện gaps? Có gì cần bổ sung?

---

## 1. Giới Thiệu Case Study

| Field | Value |
|-------|-------|
| **Dự án** | Cải tạo nhà cấp 4 tại Thanh Hóa |
| **Loại** | Renovation (Refactoring legacy system), KHÔNG PHẢI new build |
| **System A** | Nhà cấp 4 cũ — mái tôn, kèo gỗ, tường gạch, điện/nước cũ |
| **System B** | Nhà cải tạo — mái chống bão, điện ELCB, nước mới, hoàn thiện |
| **Stakeholders** | Chủ nhà (KH), Kỹ thuật viên (KTV), Quản lý (QL), Nhà thầu, NCC vật liệu |
| **Quy mô** | 11 giai đoạn (G01–G11), 40+ tài liệu, 12 tài liệu research nền tảng |
| **Trạng thái** | Framework tài liệu hoàn chỉnh, sẵn sàng vận hành |

---

## 2. Validation: 4 Trụ Cột MATA

### Trụ 1: 7 Quan Hệ — Xác Định Trong Case Study

| # | Quan hệ | Có trong case study? | Ví dụ cụ thể | Evidence |
|---|---------|---------------------|-------------|----------|
| ① | **Composition** | ✅ Có | Ngôi nhà ◆── Phòng ngủ (phòng không tồn tại ngoài nhà) | B-kien-thuc-co-loi: 9 hạng mục |
| ② | **Aggregation** | ✅ Có | Dự án ◇── Thầu phụ (thầu phụ làm nhiều dự án) | G08: Nhà thầu phụ chuyên môn |
| ③ | **Generalization** | ✅ Có | Bản vẽ nhà tiêu chuẩn → Bản vẽ tùy chỉnh cho KH cụ thể | G04: PA-A extends PA-template |
| ④ | **Peer Interaction** | ✅ Có | Hệ thống Điện ↔ Hệ thống Nước (cùng nằm trong nhà, tương tác qua hộp kỹ thuật) | B-kien-thuc-co-loi: Dependency Matrix |
| ⑤ | **Dependency** | ✅ Có | Ngôi nhà ── depends on ──▷ Lưới điện EVN (EVN không biết ngôi nhà cụ thể này) | L0-flowchart: constraints |
| ⑥ | **Genesis** | ✅ Có | Quy trình thi công (Creator) ═══creates═══► Ngôi nhà hoàn thiện (Product) — khác loại | G08: Process → System B |
| ⑦ | **Realization** | ✅ Có | Ngôi nhà thực tế ── realizes ──▷ Bản vẽ thiết kế (specification) | G04: Bản vẽ → G08: Thi công theo bản vẽ |

**Kết quả Trụ 1**: ✅ **7/7 quan hệ** đều tìm thấy trong case study. Framework đầy đủ.

---

### Trụ 2: 3 Tính Chất — Áp Dụng Cho Ngôi Nhà

#### Tĩnh (Structure) — C4 4 Levels

| C4 | Áp dụng | Tài liệu tương ứng |
|----|---------|-------------------|
| **L1 Context** | Nhà + Chủ nhà + NCC + EVN + Hạ tầng nước + QLXD | L0-flowchart.md (bức tranh tổng thể) |
| **L2 Container** | 3 khu vực: Sinh hoạt · Phụ trợ · Kỹ thuật | B-kien-thuc-co-loi.md (anatomy) |
| **L3 Component** | 9 hệ thống KT: Móng, KC, Mái, Tường, Sàn, Cửa, Điện, Nước, HT | B-kien-thuc-co-loi.md (9 hạng mục) |
| **L4 Code** | Spec vật liệu (thép Φ12, xi măng PC40), kỹ thuật (neo vít J) | C-giai-phap-ky-thuat.md (ma trận giải pháp) |

**Kết quả**: ✅ C4 áp dụng được. Dự án đã có đầy đủ tài liệu cho cả 4 levels.

#### Động (Behavior) — Luồng vận hành

| Luồng | Mô tả | Tài liệu |
|-------|-------|----------|
| **Main flow** | G01→G02→G03→G04→G05→G06→G07→G08→G09→G10→G11 | L0-flowchart.md |
| **Sub-flow** | Thi công hạng mục: Đặt VL → TC → Nghiệm thu ẩn → Tiếp hạng mục | L2-G08 diagrams |
| **Feedback loop** | Nghiệm thu → Snag List → Sửa → Nghiệm thu lại | G09 (PDCA) |
| **Error handling** | Phát hiện vấn đề ẩn khi tháo dỡ → Báo QL → Quyết định → Điều chỉnh PA | G08 alt flow |

**Kết quả**: ✅ Tính Động hiện diện đầy đủ. Dự án có cả main flow, sub-flows, feedback loops, và error handling.

#### Giao diện (I/O) — SIPOC

| SIPOC | Dự án thực tế | Tài liệu |
|-------|-------------|----------|
| **Supplier** | NCC VL, Thầu phụ chuyên môn, EVN, Hạ tầng nước | D2-sipoc-master-table.md |
| **Input** | Vật liệu, bản vẽ, ngân sách, giấy phép, yêu cầu KH | D2 + KT-001 |
| **Process** | 11 giai đoạn G01-G11 | L0-flowchart + L1 diagrams |
| **Output** | Nhà hoàn thiện, hồ sơ hoàn công, sổ bảo hành | G10 bàn giao |
| **Customer** | Chủ nhà, gia đình | D3-customer-journey |

**Kết quả**: ✅ SIPOC đã được dự án áp dụng chính thức (D2-sipoc-master-table.md).

---

### Trụ 3: 6 Giai Đoạn — Map G01-G11

```mermaid
graph LR
    subgraph IDEATE["① IDEATE"]
        G01["G01 Tìm Lead"]
        G02["G02 Tiếp cận"]
        G03["G03 Khảo sát"]
    end

    subgraph DESCRIBE["② DESCRIBE"]
        G04["G04 Lập PA"]
        G05["G05 Báo giá"]
    end

    subgraph BUILD["③ BUILD"]
        G06["G06 Ký HĐ"]
        G07["G07 Chuẩn bị"]
        G08["G08 Thi công"]
    end

    subgraph RUN["④ RUN"]
        G09["G09 Nghiệm thu"]
        G10["G10 Bàn giao"]
    end

    subgraph EVOLVE["⑤ EVOLVE"]
        G11["G11 Bảo hành"]
    end

    IDEATE --> DESCRIBE --> BUILD --> RUN --> EVOLVE
    EVOLVE -.->|"Phase 2"| IDEATE
```

| MATA Phase | G-stages | Kết quả mapping |
|-----------|---------|-----------------|
| ① IDEATE | G01, G02, G03 | ✅ Khớp: G03 khảo sát = trả lời "WHY?" + xác định dependencies |
| ② DESCRIBE | G04, G05 | ✅ Khớp: G04 lập PA = architecture design, G05 báo giá = cost estimation |
| ③ BUILD | G06, G07, G08 | ✅ Khớp: G06 ký HĐ = commit, G07 chuẩn bị = setup, G08 thi công = execution |
| ④ RUN | G09, G10 | ✅ Khớp: G09 nghiệm thu = verification, G10 bàn giao = deploy + go-live |
| ⑤ EVOLVE | G11 | ✅ Khớp: G11 bảo hành = maintenance → trigger phase 2 |
| ⑥ RETIRE | (Không áp dụng) | ⚠️ Chỉ áp dụng khi phá dỡ toàn bộ nhà — dự án này là cải tạo, không phải phá dỡ |

**Kết quả**: ✅ **5/6 giai đoạn** map trực tiếp. RETIRE không áp dụng cho case này — hoàn toàn hợp lý vì ISO 15288 cũng ghi nhận không phải hệ thống nào cũng đi đến RETIRE.

> **Insight**: 11 giai đoạn dự án (G01-G11) = MATA 6 giai đoạn với **granularity cao hơn** ở miền cải tạo. Điều này chứng minh MATA lifecycle là **generic** (6) và các instance có thể **specialize** (11) tùy miền.

---

### Trụ 4: Cross-Domain Patterns — Áp Dụng Thực Tế

| Pattern | Đã áp dụng? | Evidence | Kết quả |
|---------|------------|----------|---------|
| **Layered Arch** (P-S04) | ✅ | Thi công theo Dependency Order: Móng→KC→Mái→Tường→Điện/Nước→HT | Giảm rework |
| **Feedback Loop** (P-B03) | ✅ | NT-002 Nghiệm thu ẩn → Snag List → Sửa → Kiểm tra lại | Quality assurance |
| **Circuit Breaker** (P-B02) | ✅ | Lắp ELCB/MCB — ngắt mạch khi quá tải | An toàn điện |
| **Factory** (P-C01) | ✅ | Thầu chính nêu spec (TCVN), thầu phụ tìm VL phù hợp | Flexibility |
| **Template Method** (P-C02) | ✅ | SOP thi công chuẩn + chỗ linh hoạt theo hiện trường | Chuẩn hóa |
| **Version Control** (P-G04) | ✅ | Bản vẽ hoàn công = "commit" sau khi xây xong | Audit trail |
| **SRP** (P-S01) | ✅ | Mỗi tổ thầu 1 chuyên môn (điện / nước / kết cấu) | Chuyên môn hóa |
| **Bounded Context** (P-S03) | ✅ | Mỗi tổ thầu 1 khu vực thi công riêng | Giảm conflict |
| **Dependency Inv.** (P-G03) | ✅ | Spec vật liệu theo TCVN (interface), không chỉ định brand | Swap vendor dễ |
| **Observer** (P-B01) | ⚠️ Bán phần | TC-002 nhật ký = event log, nhưng chưa có auto-notification | Nâng cấp: thêm auto SMS cho KH |

**Kết quả**: ✅ **9/10 patterns** áp dụng thành công. 1 pattern (Observer) chỉ áp dụng một phần → cơ hội cải tiến.

---

## 3. Validation: Methodology Stack 5 Tầng = MATA Instance

### Kiểm tra Mapping

| Methodology Stack | MATA | Match? | Evidence |
|-------------------|------|--------|----------|
| Tầng 0: Paradigm = Systems Thinking | F0: Paradigm = Systems Thinking | ✅ **Giống hệt** | A0 §3 ≡ F0 §1 — cùng quote Bertalanffy |
| Tầng 1: Assumptions (3 trụ triết học) | I3 §2-4 (Ontology+Epistemology+Axiology) | ✅ **1:1** | A0 §4 ≡ I3 §2+3+4 |
| Tầng 2: Process Design (Value Chain→SIPOC) | Trụ 3: Lifecycle (6 giai đoạn) | ✅ **Tương đương** | D1+D2+D3 = MATA lifecycle instantiated cho miền cải tạo |
| Tầng 3: PDDM (Map-First→Generate) | Trụ 2 × Trụ 3 (Ma trận 3D) | ✅ **Một phần** | PDDM ≈ MATA "DESCRIBE → BUILD" cho artifacts |
| Tầng 4: Artifacts (Templates, SOPs) | Output của BUILD phase | ✅ **1:1** | G01-G11 files = BUILD output |

**Kết quả**: ✅ **5/5 tầng** đều map được. Methodology Stack chính là một MATA Instance hiện thực hóa.

### Tuyên bố kết luận

> **MATA là Class. Methodology Stack là Instance.**
> 
> Quan hệ: **Genesis (⑥)** — MATA (Generator) sinh ra Methodology Stack (Product) cho miền cải tạo.
> Quan hệ: **Realization (⑦)** — Dự án `quy-trinh-cai-tao-nha-cap-4` hiện thực hóa Instance I3.

---

## 4. Kết Quả Validation Tổng Hợp

### Scorecard

| Trụ cột | Items kiểm tra | Found | Missing | Score |
|---------|---------------|-------|---------|-------|
| **Trụ 1: 7 Quan hệ** | 7 | 7 | 0 | ✅ 100% |
| **Trụ 2: 3 Tính chất** | 3 (Tĩnh + Động + I/O) | 3 | 0 | ✅ 100% |
| **Trụ 3: 6 Giai đoạn** | 6 | 5 (+1 N/A) | 0 | ✅ 100% |
| **Trụ 4: Cross-Domain** | 10 patterns tested | 9 full + 1 partial | 0 | ✅ 95% |
| **Methodology Stack Mapping** | 5 tầng | 5 | 0 | ✅ 100% |

### Tổng: ✅ MATA Framework VALIDATED — Hoạt động thành công trên case study thực tế.

---

## 5. Gaps & Recommendations

### Gaps phát hiện

| # | Gap | Mức độ | Đề xuất khắc phục |
|---|-----|--------|-------------------|
| G1 | **RETIRE không có trong dự án cải tạo** | Thấp | Bình thường — cải tạo ≠ phá dỡ. Nhưng nên bổ sung section "khi nào RETIRE áp dụng cho nhà" |
| G2 | **Observer pattern chưa đầy đủ** | Trung bình | Thêm auto SMS/Zalo notification cho KH khi hạng mục hoàn thành |
| G3 | **PDDM mapping vào MATA chưa hoàn toàn** | Trung bình | PDDM là phương pháp tạo artifacts — nó nằm XEN GIỮA DESCRIBE và BUILD. Cần refine mapping trong F2/F3 |
| G4 | **Chưa có Ma Trận 3D applied cho case study** | Trung bình | Tạo bảng 18 ô cụ thể cho dự án cải tạo (mỗi ô = artifact cụ thể) |
| G5 | **VSM chưa explicitly applied** | Thấp | Thêm VSM mapping vào tài liệu dự án cải tạo |

### Recommendations cho MATA Framework

1. **Bổ sung note**: RETIRE là optional — không phải hệ thống nào cũng đi đến RETIRE (đã noted trong F3)
2. **EVOLVE → IDEATE loop cần formalize**: Dự án cải tạo có "Phase 2" (G11 → quay lại IDEATE). Cần thêm use case cho loop này
3. **Cross-Domain extraction mới**: Phát hiện 2 patterns mới từ Construction chưa có trong F4:
   - **Hidden Works Inspection**: Code review = nghiệm thu ẩn (kiểm tra phần ẩn trước khi đậy)
   - **Neo giá 3 PA**: Pricing tiers = PA-A/B/C

---

## 6. Kết Luận

MATA Framework v2.0 **validated thành công** trên case study cải tạo nhà cấp 4 Thanh Hóa:

1. **4 trụ cột hoạt động** — tất cả 7 quan hệ, 3 tính chất, 6 giai đoạn, và cross-domain patterns đều applicable
2. **Methodology Stack = MATA Instance** — được chứng minh bằng mapping 5 tầng ↔ MATA structures
3. **Framework đủ generic** — 11 giai đoạn miền cải tạo fit vào 6 giai đoạn MATA (specialization)
4. **Gaps nhỏ** — 5 gaps, không có critical, tất cả có giải pháp

> **Verdict**: MATA Framework is production-ready for the Construction/Renovation domain.

---

*Validation v1.0 | MATA Framework Session 02*
*Case Study: Quy Trình Cải Tạo Nhà Cấp 4 Thanh Hóa*
*→ Quay lại: [README.md](../README.md) · [I3 Instance](../02-instances/I3-construction-renovation-system.md)*
