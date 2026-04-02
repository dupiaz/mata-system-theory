# 🚀 SESSION-03 PROMPT
### *Copy toàn bộ nội dung file này làm prompt mở đầu phiên chat mới*

---

## Ngữ Cảnh

Tôi đang xây dựng **MATA Framework v2.0** (Meta-Architecture for Thinking About Systems) — một bộ phương pháp luận tổng quát để tạo ra, mô tả, vận hành và cải tiến bất kỳ loại hệ thống nhân tạo nào.

### Workspace
- **Repo**: https://github.com/dupiaz/mata-system-theory
- **Local**: `d:\github\mata-system-theory`

### Phiên 1 đã hoàn thành (SESSION-01-JOURNAL.md)
- Brainstorm + Research → Xây dựng toàn bộ nền tảng framework
- 12 files, 2,459 dòng trong 3 thư mục (00-foundation, 01-reference, 02-instances)
- 4 trụ cột: 7 Quan hệ, 3 Tính chất, 6 Giai đoạn, Cross-Domain Patterns
- 2 instances hoàn chỉnh: Software System (I1) + Enterprise System (I2)
- 15 nguồn tham chiếu + Ma trận đẳng cấu tra nhanh

### Phiên 2 đã hoàn thành (SESSION-02-JOURNAL.md)
- I3: Instance Cải tạo nhà (~400 dòng) — chứng minh Methodology Stack 5 tầng = MATA Instance
- F2A: 18 Sequence Diagrams cho Ma Trận 3D (6 phases × 3 properties)
- V1: Validation case study (Scorecard: 95-100% pass)
- F5: Anti-Patterns Library (12 anti-patterns, 5 nhóm)
- R3: Decision Matrix cho 7 quan hệ (Decision Tree + Tables + Scenarios)
- KI: Knowledge Item cho MATA Framework (tại `C:\Users\dungn\.gemini\antigravity\knowledge\mata-framework\`)
- Insights: Methodology Stack = MATA Instance (Genesis ⑥ + Realization ⑦), 2 new patterns discovered

### Cấu trúc hiện tại
```
d:\github\mata-system-theory\
├── README.md                                  ← Hub điều hướng (updated Session 02)
├── SESSION-01-JOURNAL.md                      ← Nhật ký phiên 1
├── SESSION-02-JOURNAL.md                      ← Nhật ký phiên 2
├── 00-foundation/
│   ├── F0-paradigm.md                         ← Systems Thinking + Boulding Hierarchy
│   ├── F1-seven-relationships.md              ← 7 quan hệ + lifecycle mapping
│   ├── F2-three-properties.md                 ← 3 tính chất + C4 + Ma trận 3D
│   ├── F2A-3d-matrix-diagrams.md              ← 18 Sequence Diagrams (NEW S02)
│   ├── F3-lifecycle-phases.md                 ← 6 giai đoạn + ISO 15288
│   ├── F4-cross-domain-patterns.md            ← 12 patterns (S/B/C/G)
│   └── F5-anti-patterns.md                    ← 12 anti-patterns (NEW S02)
├── 01-reference/
│   ├── R1-bibliography.md                     ← 15 nguồn xếp 4 tầng
│   ├── R2-isomorphism-matrix.md               ← Ma trận đẳng cấu 28+ concepts × 3 miền
│   └── R3-decision-matrix.md                  ← Bảng quyết định 7 quan hệ (NEW S02)
├── 02-instances/
│   ├── I0-instance-template.md                ← Template trống
│   ├── I1-software-system.md                  ← Instance: Phần mềm
│   ├── I2-enterprise-system.md                ← Instance: Doanh nghiệp
│   └── I3-construction-renovation-system.md   ← Instance: Cải tạo nhà (NEW S02)
└── 03-validation/
    └── V1-validation-cai-tao-nha.md           ← Validation case study (NEW S02)
```

---

## Nhiệm Vụ Phiên 3

### Ưu tiên cao
1. **I4: Instance Hệ thống Giáo dục** — Instance mới để test MATA trên miền hoàn toàn khác (không phải construction/SW/enterprise). Chứng minh MATA thực sự phổ quát.
2. **F4 Update**: Thêm 2 patterns mới phát hiện từ validation Session 02:
   - **Hidden Works Inspection** (Construction → SW = Code Review)
   - **Neo giá 3 phương án** (Construction → SW = Pricing Tiers)
3. **V1 Gaps Fix**: Khắc phục 5 gaps phát hiện trong validation:
   - G1: RETIRE section cho nhà
   - G2: Observer pattern completion (auto SMS/Zalo)
   - G3: PDDM ↔ MATA mapping refine
   - G4: Ma Trận 3D applied cụ thể cho dự án
   - G5: VSM explicit trong tài liệu dự án

### Ưu tiên trung bình
4. **R2 Update**: Bổ sung Construction column đầy đủ trong Isomorphism Matrix
5. **Interactive Web Tool**: Tạo web app cho Ma trận Đẳng cấu — input miền A + concept → output miền B equivalent
6. **MATA Ontology Map**: Tạo bản đồ tổng thể quan hệ giữa các files/concepts bằng Mermaid

### Lưu ý
- Đọc `SESSION-02-JOURNAL.md` để hiểu quá trình tư duy phiên trước
- KI `mata-framework` chứa meta-prompt tóm tắt framework — reference khi cần
- KI `methodology-stack` chứa Methodology Stack 5 tầng — đã chứng minh = MATA Instance

---

## Quy Trình Kết Thúc Phiên (BẮT BUỘC)

Sau khi hoàn thành nhiệm vụ chính của phiên, **LUÔN** thực hiện các bước sau:

### Bước 1: Ghi Nhật Ký
Tạo `SESSION-[NN]-JOURNAL.md` với format:
- Từng bước tư duy đã thực hiện
- Kết quả đạt được sau mỗi bước
- Kết quả tổng thể cuối phiên
- Phát hiện / insights quan trọng
- Đề xuất nhiệm vụ cho phiên tiếp theo

### Bước 2: Tạo Prompt Phiên Sau
Tạo `SESSION-[NN+1]-PROMPT.md` với:
- Ngữ cảnh đầy đủ (workspace, cấu trúc hiện tại)
- Tóm tắt những gì đã làm ở các phiên trước
- Nhiệm vụ cụ thể cho phiên sau (ưu tiên cao / trung bình)
- Nhắc lại quy trình kết thúc phiên này

### Bước 3: Đồng Bộ GitHub
```bash
git add -A
git commit -m "Session [NN]: [Mô tả ngắn gọn nhiệm vụ chính đã hoàn thành]"
git push
```

---

*Prompt cho Session 03 | Tạo bởi Session 02 | 2026-04-02*
