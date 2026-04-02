# 🚀 SESSION-02 PROMPT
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

### Cấu trúc hiện tại
```
d:\github\mata-system-theory\
├── README.md                          ← Hub điều hướng
├── SESSION-01-JOURNAL.md              ← Nhật ký phiên 1
├── 00-foundation/
│   ├── F0-paradigm.md                 ← Systems Thinking + Boulding Hierarchy
│   ├── F1-seven-relationships.md      ← 7 quan hệ + lifecycle mapping
│   ├── F2-three-properties.md         ← 3 tính chất + C4 + Ma trận 3D
│   ├── F3-lifecycle-phases.md         ← 6 giai đoạn + ISO 15288
│   └── F4-cross-domain-patterns.md    ← 12 patterns (S/B/C/G)
├── 01-reference/
│   ├── R1-bibliography.md             ← 15 nguồn xếp 4 tầng
│   └── R2-isomorphism-matrix.md       ← Ma trận đẳng cấu 28+ concepts × 3 miền
└── 02-instances/
    ├── I0-instance-template.md        ← Template trống
    ├── I1-software-system.md          ← Instance: Phần mềm
    └── I2-enterprise-system.md        ← Instance: Doanh nghiệp
```

---

## Nhiệm Vụ Phiên 2

### Ưu tiên cao
1. **I3: Instance Xây dựng/Cải tạo nhà** — Tạo instance mới kết nối MATA với dự án cải tạo nhà hiện tại (`d:\github\quy-trinh-cai-tao-nha-cap-4`). Chứng minh Methodology Stack 5 tầng là một MATA instance.
2. **Sequence Diagrams chi tiết** — Bổ sung sequence diagrams cho mỗi ô trong Ma trận 3D (Phase × Property × Domain). File F2 hiện có ma trận nhưng chưa có diagrams đầy đủ.
3. **Validation** — Lấy dự án cải tạo nhà làm case study, "chạy" qua MATA từ Ideate → Run để validate framework hoạt động thực tế.

### Ưu tiên trung bình
4. **Knowledge Item** — Tạo KI cho MATA framework (tương tự KI Methodology Stack đã có tại `C:\Users\dungn\.gemini\antigravity\knowledge\methodology-stack\`)
5. **Anti-Patterns Library (F5)** — Bổ sung các anti-patterns phổ biến khi vi phạm MATA principles
6. **Decision Matrix** — Bảng quyết định: khi nào dùng Composition vs Aggregation, Genesis vs Generalization, v.v.

### Lưu ý
- Đọc `SESSION-01-JOURNAL.md` để hiểu quá trình tư duy phiên trước
- Đọc các files trong `00-foundation/` để nắm framework hiện tại trước khi bổ sung
- KI `methodology-stack` chứa Methodology Stack 5 tầng — cần reference khi làm I3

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

*Prompt cho Session 02 | Tạo bởi Session 01 | 2026-04-02*
