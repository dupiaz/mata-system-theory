# I0 — Instance Template
### *Dùng template này khi muốn áp dụng MATA cho một miền cụ thể*

---

> **Hướng dẫn**: Copy file này, đổi tên thành `I[N]-[domain-name].md`, và điền vào các mục bên dưới.

---

## 1. Domain Definition

| Field | Value |
|-------|-------|
| **Tên miền** | [Ví dụ: Hệ thống phần mềm] |
| **Mô tả** | [1-2 câu mô tả miền] |
| **Boulding Level** | [Level 1-9, xem F0-paradigm.md] |
| **Stakeholders chính** | [Ai tham gia hệ thống?] |

---

## 2. Ontology — Hệ thống gồm những gì?

### 2.1. Subsystems / Components
| # | Tên thành phần | Loại quan hệ với hệ thống cha | Mô tả |
|---|---------------|-------------------------------|-------|
| 1 | [Component 1] | Composition / Aggregation | [Mô tả] |
| 2 | [Component 2] | Composition / Aggregation | [Mô tả] |

### 2.2. External Dependencies
| # | Dependency | Loại quan hệ | Mô tả |
|---|-----------|-------------|-------|
| 1 | [External System 1] | Dependency / Peer Interaction | [Mô tả] |

---

## 3. Epistemology — Biết bằng cách nào?

| Câu hỏi | Trả lời |
|---------|---------|
| Cách thu thập thông tin về hệ thống? | [Khảo sát? Đo đạc? Phỏng vấn? Analytics?] |
| Cách đánh giá hệ thống hoạt động tốt? | [KPIs? Test? Audit?] |
| Cách phát hiện vấn đề? | [Monitoring? Review? Feedback?] |

---

## 4. Axiology — Cái gì quan trọng nhất?

Xếp hạng ưu tiên (1 = quan trọng nhất):

| Rank | Giá trị | Giải thích |
|------|---------|------------|
| 1 | [Ví dụ: An toàn] | [Tại sao?] |
| 2 | [Ví dụ: Chi phí] | [Tại sao?] |
| 3 | [Ví dụ: Tốc độ] | [Tại sao?] |

---

## 5. Áp Dụng 3 Tính Chất (Trụ 2)

### 5.1. Tĩnh — Cấu trúc

**C4 Zoom Levels cho miền này:**

| C4 Level | Áp dụng cho miền này |
|----------|---------------------|
| L1 Context | [Hệ thống + ai/cái gì bên ngoài] |
| L2 Container | [Các "hộp" lớn bên trong] |
| L3 Component | [Chi tiết bên trong mỗi "hộp"] |
| L4 Code | [Chi tiết implementation - nếu cần] |

### 5.2. Động — Hành vi

Các luồng tương tác chính bên trong hệ thống:

| # | Luồng | Trigger | Kết quả |
|---|-------|---------|---------|
| 1 | [Luồng chính 1] | [Sự kiện kích hoạt] | [Kết quả] |
| 2 | [Luồng chính 2] | [Sự kiện kích hoạt] | [Kết quả] |

### 5.3. Giao diện ngoài — I/O

| SIPOC Element | Áp dụng cho miền này |
|--------------|---------------------|
| Supplier | [Ai cung cấp input?] |
| Input | [Hệ thống nhận gì?] |
| Process | [Xử lý chính là gì?] |
| Output | [Hệ thống trả ra gì?] |
| Customer | [Ai nhận output?] |

---

## 6. Áp Dụng 6 Giai Đoạn (Trụ 3)

Cho mỗi giai đoạn, liệt kê artifacts cụ thể cho miền này:

| # | Giai đoạn | Artifacts cụ thể | Quan hệ kích hoạt |
|---|-----------|------------------|-------------------|
| ① | IDEATE | [Artifacts...] | Dependency |
| ② | DESCRIBE | [Artifacts...] | Composition, Realization |
| ③ | BUILD | [Artifacts...] | Genesis, Composition |
| ④ | RUN | [Artifacts...] | Peer Interaction |
| ⑤ | EVOLVE | [Artifacts...] | Generalization |
| ⑥ | RETIRE | [Artifacts...] | Aggregation (dismantle) |

---

## 7. Cross-Domain Insights (Trụ 4)

Patterns từ các miền khác có thể áp dụng cho miền này:

| Pattern áp dụng | Từ miền | Cách áp dụng | Kết quả kỳ vọng |
|----------------|---------|-------------|-----------------|
| [Pattern 1] | [Miền gốc] | [Cách dịch sang miền này] | [Lợi ích] |
| [Pattern 2] | [Miền gốc] | [Cách dịch sang miền này] | [Lợi ích] |

---

*Template v1.0 | MATA Framework*
*→ Quay lại: [README.md](../README.md)*
