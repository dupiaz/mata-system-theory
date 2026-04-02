# 🧠 MATA — Meta-Architecture for Thinking About Systems
### *Framework phổ quát để tạo ra, mô tả, vận hành và cải tiến bất kỳ loại hệ thống nào*

---

> **"Thế giới là hệ thống — các bộ phận có quan hệ phụ thuộc, tạo ra hành vi nổi trội mà một bộ phận đơn lẻ không có."**
> — Ludwig von Bertalanffy, *General System Theory* (1968)

---

## Tổng Quan

**MATA** (Meta-Architecture for Thinking About Systems) là một bộ phương pháp luận tổng quát — một "siêu framework" — giúp bạn **tư duy, thiết kế, xây dựng, vận hành và cải tiến** bất kỳ loại hệ thống nhân tạo nào: doanh nghiệp, phần mềm, quy trình, tổ chức, hoặc bất kỳ thứ gì khác.

MATA không phải là một phương pháp luận cụ thể cho một miền. Nó là **generator** — hệ thống sinh ra các phương pháp luận cụ thể (gọi là **Instances**) cho từng miền.

```
MATA (Class / Generator)
├── Instance: Software System Methodology
├── Instance: Enterprise System Methodology  
├── Instance: Construction/Renovation Methodology  ← NEW (Session 02)
└── Instance: [Bất kỳ miền nào khác]
```

---

## 4 Trụ Cột

MATA được xây trên **4 trụ cột** bổ trợ lẫn nhau:

```
┌─────────────────────────────────────────────────────────────────┐
│                     MATA FRAMEWORK v2.0                         │
├──────────────┬──────────────┬───────────────┬──────────────────┤
│ Trụ 1        │ Trụ 2        │ Trụ 3         │ Trụ 4            │
│ 7 QUAN HỆ    │ 3 TÍNH CHẤT  │ 6 GIAI ĐOẠN   │ CROSS-DOMAIN     │
│ giữa các     │ của một      │ vòng đời      │ PATTERN LEARNING  │
│ hệ thống     │ hệ thống     │ hệ thống      │                  │
├──────────────┼──────────────┼───────────────┼──────────────────┤
│ Genesis      │ Static       │ 1. Ideate     │ Isomorphism       │
│ Composition  │ Dynamic      │ 2. Describe   │ Library           │
│ Aggregation  │ External I/O │ 3. Build      │                  │
│ Interaction  │              │ 4. Run        │ Pattern           │
│ Dependency   │              │ 5. Evolve     │ Extraction        │
│ Generalizat. │              │ 6. Retire     │                  │
│ Realization  │              │               │ Pattern           │
│              │              │               │ Application       │
└──────────────┴──────────────┴───────────────┴──────────────────┘
```

---

## Cấu Trúc Tài Liệu

### 📗 00-foundation/ — Nền Tảng Lý Thuyết
| File | Nội dung |
|------|----------|
| [F0-paradigm.md](00-foundation/F0-paradigm.md) | Tầng 0: Systems Thinking Paradigm |
| [F1-seven-relationships.md](00-foundation/F1-seven-relationships.md) | Trụ 1: 7 loại quan hệ giữa các hệ thống |
| [F2-three-properties.md](00-foundation/F2-three-properties.md) | Trụ 2: 3 tính chất + C4 Model integration |
| [F2A-3d-matrix-diagrams.md](00-foundation/F2A-3d-matrix-diagrams.md) | 📊 18 Sequence Diagrams cho Ma Trận 3D |
| [F3-lifecycle-phases.md](00-foundation/F3-lifecycle-phases.md) | Trụ 3: 6 giai đoạn vòng đời |
| [F4-cross-domain-patterns.md](00-foundation/F4-cross-domain-patterns.md) | Trụ 4: Cross-Domain Pattern Library |
| [F5-anti-patterns.md](00-foundation/F5-anti-patterns.md) | ⚠️ 12 Anti-Patterns phổ biến |

### 📘 01-reference/ — Tài Liệu Tham Chiếu
| File | Nội dung |
|------|----------|
| [R1-bibliography.md](01-reference/R1-bibliography.md) | 15 nguồn tham chiếu uy tín |
| [R2-isomorphism-matrix.md](01-reference/R2-isomorphism-matrix.md) | Ma trận đẳng cấu cross-domain |
| [R3-decision-matrix.md](01-reference/R3-decision-matrix.md) | 🔀 Bảng quyết định: khi nào dùng quan hệ nào? |

### 📙 02-instances/ — Instances (Ứng dụng cụ thể)
| File | Nội dung |
|------|----------|
| [I0-instance-template.md](02-instances/I0-instance-template.md) | Template trống: dùng khi tạo hệ thống mới |
| [I1-software-system.md](02-instances/I1-software-system.md) | Instance: Hệ thống phần mềm |
| [I2-enterprise-system.md](02-instances/I2-enterprise-system.md) | Instance: Hệ thống doanh nghiệp |
| [I3-construction-renovation-system.md](02-instances/I3-construction-renovation-system.md) | 🏗️ Instance: Xây dựng / Cải tạo nhà |

### 📕 03-validation/ — Validation & Case Studies
| File | Nội dung |
|------|----------|
| [V1-validation-cai-tao-nha.md](03-validation/V1-validation-cai-tao-nha.md) | ✅ Case study: Cải tạo nhà cấp 4 Thanh Hóa |

---

## Nền Tảng Lý Thuyết

| Nguồn | Tác giả | Đóng góp |
|-------|---------|----------|
| *General System Theory* | Bertalanffy (1968) | Isomorphism xuyên miền |
| *"Skeleton of Science"* | Boulding (1956) | 9 cấp độ phức tạp hệ thống |
| *Cybernetics* | Wiener (1948) | Feedback loops |
| *An Introduction to Cybernetics* | Ashby (1956) | Law of Requisite Variety |
| *Thinking in Systems* | Meadows (2008) | Tổng hợp Systems Thinking |
| *Brain of the Firm (VSM)* | Beer (1972) | 5 subsystems viable |
| ISO/IEC/IEEE 15288:2023 | ISO | Lifecycle processes cho human-made systems |

→ Danh sách đầy đủ: [R1-bibliography.md](01-reference/R1-bibliography.md)

---

## Cách Sử Dụng MATA

### Khi muốn tạo hệ thống mới cho một miền bất kỳ:

```
1. Đọc F0 (Paradigm) → Xác nhận Systems Thinking là paradigm
2. Dùng F1 (7 Quan hệ) → Xác định hệ thống mới liên kết với những hệ thống nào
3. Dùng F2 (3 Tính chất) → Mô tả hệ thống: cấu trúc, hành vi, giao diện
4. Dùng F3 (6 Giai đoạn) → Xác định hệ thống đang ở giai đoạn nào
5. Dùng F4 (Patterns) → Tìm pattern từ miền khác có thể áp dụng
6. Dùng I0 (Template) → Tạo Instance mới cho miền cụ thể
7. Dùng F5 (Anti-Patterns) → Kiểm tra: có vi phạm nguyên tắc nào không?
8. Dùng R3 (Decision Matrix) → Chọn đúng quan hệ giữa các thành phần
```

### Khi muốn học cross-domain:
```
1. Đọc R2 (Ma trận đẳng cấu) → Tìm mapping giữa 2 miền
2. Extract pattern từ miền A → Translate → Apply cho miền B
3. Kiểm tra F5 Anti-Pattern AP-09 (Cargo Cult) → Đừng copy mù quáng!
```

---

## Thống Kê

| Metric | Session 01 | Session 02 | Total |
|--------|-----------|-----------|-------|
| Files | 12 | +6 | **18** |
| Foundation docs | 5 (F0-F4) | +2 (F2A, F5) | **7** |
| Reference docs | 2 (R1-R2) | +1 (R3) | **3** |
| Instances | 3 (I0-I2) | +1 (I3) | **4** |
| Validation | 0 | +1 (V1) | **1** |
| Patterns | 12 | 12 | **12** |
| Anti-Patterns | 0 | +12 | **12** |
| Cross-domain mappings | 28+ | 28+ | **28+** |

---

*MATA Framework v2.0 | 2026-04-02 | License: CC BY 4.0*
