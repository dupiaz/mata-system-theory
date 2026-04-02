# F5 — Anti-Patterns Library
### *Các lỗi phổ biến khi vi phạm MATA Principles*

---

> **Mục đích**: Nhận diện và phòng tránh các anti-patterns thường gặp khi áp dụng MATA framework. Mỗi anti-pattern có: biểu hiện, nguyên nhân, hậu quả, và cách khắc phục.

---

## Nhóm 1: Vi Phạm Paradigm Coherence

### AP-01: Artifact-First — Bắt Đầu Từ Tầng 4

| Aspect | Mô tả |
|--------|-------|
| **Vi phạm** | Paradigm Coherence (F0 §5) |
| **Biểu hiện** | Tạo template/form/SOP trước → rồi mới nghĩ paradigm sau |
| **Nguyên nhân** | Áp lực delivery, muốn "ra sản phẩm" nhanh |
| **Hậu quả** | Template sai ontology → phải viết lại khi phát hiện mâu thuẫn |
| **Ví dụ SW** | Tạo DB schema trước khi hiểu domain model → migration liên tục |
| **Ví dụ Enterprise** | Tạo org chart trước khi xác định business model → restructure liên tục |
| **Ví dụ Construction** | Mua vật liệu trước khi khảo sát → vật liệu sai spec → lãng phí |
| **Fix** | **Luôn bắt đầu từ Tầng 0** (Paradigm) → Tầng 1 → Tầng 2 → Tầng 3 → Tầng 4 |

---

### AP-02: Implicit Paradigm — Paradigm Ẩn

| Aspect | Mô tả |
|--------|-------|
| **Vi phạm** | Paradigm Coherence — không explicit hóa paradigm |
| **Biểu hiện** | Mọi người "ngầm hiểu" paradigm nhưng không ai viết ra → mỗi người hiểu khác nhau |
| **Nguyên nhân** | Giả định "ai cũng biết", lười document |
| **Hậu quả** | Members mới suy diễn sai → tạo artifacts mâu thuẫn |
| **Ví dụ SW** | Team không có ADR → mỗi dev tự chọn architecture pattern → monolith + microservice + serverless cùng lúc |
| **Ví dụ Enterprise** | CEO không formalize vision → mỗi BU tự interpret → chiến lược mâu thuẫn |
| **Ví dụ Construction** | Không explicit "an toàn > chi phí" → thầu phụ cắt giảm kèo chống bão để tiết kiệm |
| **Fix** | Tạo document Tầng 0 + Tầng 1 (xem A0-methodology-stack làm mẫu) |

---

## Nhóm 2: Vi Phạm Quan Hệ (Trụ 1)

### AP-03: Monolith Thinking — Composition-Only

| Aspect | Mô tả |
|--------|-------|
| **Vi phạm** | Chỉ dùng Composition (①), bỏ qua Aggregation (②) |
| **Biểu hiện** | Gom mọi thứ vào 1 hệ thống duy nhất, lifecycle gắn chặt tất cả |
| **Nguyên nhân** | Đơn giản hóa quá mức, sợ phức tạp |
| **Hậu quả** | Brittleness — hỏng 1 phần = hỏng tất cả, khó thay thế component |
| **Ví dụ SW** | Monolith database — tất cả services dùng chung 1 DB → DB chết = tất cả chết |
| **Ví dụ Enterprise** | Tất cả nhân viên thuộc 1 phòng duy nhất (không có chuyên môn hóa) |
| **Ví dụ Construction** | Đổ bê tông liền khối tường + sàn + mái → sửa 1 phần phải phá cả cụm |
| **Fix** | Xác định đâu nên **Aggregation** (B có thể tách ra, tái sử dụng) |

---

### AP-04: Orphan System — Hệ Thống Mồ Côi

| Aspect | Mô tả |
|--------|-------|
| **Vi phạm** | Thiếu quan hệ — hệ thống không kết nối với hệ thống nào |
| **Biểu hiện** | Tạo component/service/team nhưng không xác định relationships |
| **Nguyên nhân** | Copy-paste từ nơi khác mà không adapt, tạo "vì ai đó yêu cầu" |
| **Hậu quả** | Component tồn tại nhưng không ai dùng → waste, confusion |
| **Ví dụ SW** | Service được deploy nhưng không có consumer → chạy tốn resource |
| **Ví dụ Enterprise** | Phòng ban được lập nhưng không rõ output đi đâu → overhead |
| **Ví dụ Construction** | Phòng được xây nhưng không rõ công năng → lãng phí diện tích |
| **Fix** | Mỗi component phải có ≥1 quan hệ rõ ràng (xem F1) |

---

### AP-05: Circular Dependency — Phụ Thuộc Vòng

| Aspect | Mô tả |
|--------|-------|
| **Vi phạm** | Dependency (⑤) tạo vòng: A → B → C → A |
| **Biểu hiện** | A cần B để chạy, B cần C, C cần A → deadlock khi khởi tạo |
| **Nguyên nhân** | Thiết kế thiếu phân tích dependency graph |
| **Hậu quả** | Deadlock, bootstrapping problem, brittle system |
| **Ví dụ SW** | Service A calls Service B, B calls C, C calls A → circular dependency |
| **Ví dụ Enterprise** | Phòng A chờ phòng B approve, B chờ C, C chờ A |
| **Ví dụ Construction** | Điện cần đi trước tường, nhưng tường nên xong trước điện (conflict) |
| **Fix** | Dependency Inversion (P-G03): phụ thuộc vào interface/abstraction, phá vòng bằng contract |

---

## Nhóm 3: Vi Phạm Lifecycle (Trụ 3)

### AP-06: Dependency-Order Violation — Thi Công Ngược Trình Tự

| Aspect | Mô tả |
|--------|-------|
| **Vi phạm** | BUILD phase — không theo dependency order |
| **Biểu hiện** | Xây component phụ thuộc trước khi component gốc hoàn thành |
| **Nguyên nhân** | Thiếu kiên nhẫn, áp lực tiến độ, không có dependency graph |
| **Hậu quả** | Rework — phải phá/sửa lại, chi phí gấp 2-5x |
| **Ví dụ SW** | Viết UI trước khi API spec ổn định → phải viết lại khi API thay đổi |
| **Ví dụ Enterprise** | Hire staff trước khi xác định job description → misfit |
| **Ví dụ Construction** | Sơn tường trước khi lắp điện → phải đục tường luồn dây → sơn lại |
| **Fix** | Luôn vẽ **dependency graph** trước khi BUILD. Topological sort xác định thứ tự |

---

### AP-07: Missing RETIRE — Quên Khai Tử

| Aspect | Mô tả |
|--------|-------|
| **Vi phạm** | Lifecycle blindspot — không bao giờ plan cho RETIRE |
| **Biểu hiện** | Hệ thống sống mãi dù đã hết giá trị, tích lũy technical/organizational debt |
| **Nguyên nhân** | Sunk cost fallacy, sợ thay đổi, thiếu governance |
| **Hậu quả** | Legacy debt chồng chất, chi phí bảo trì tăng mà giá trị giảm |
| **Ví dụ SW** | Service cũ vẫn chạy vì "có 2 clients dùng" → tốn chi phí maintain |
| **Ví dụ Enterprise** | Sản phẩm lỗi thời vẫn bán vì "từ trước giờ vẫn thế" |
| **Ví dụ Construction** | Nhà xuống cấp nghiêm trọng nhưng không phá dỡ → nguy hiểm cho người ở |
| **Fix** | Lên kế hoạch RETIRE **ngay khi IDEATE** (retirement criteria) |

---

### AP-08: Skipping DESCRIBE — Nhảy Thẳng Vào BUILD

| Aspect | Mô tả |
|--------|-------|
| **Vi phạm** | Bỏ qua giai đoạn DESCRIBE, đi thẳng từ IDEATE → BUILD |
| **Biểu hiện** | "Viết code/xây luôn đi, thiết kế sau" |
| **Nguyên nhân** | Thiếu kiên nhẫn, overconfidence, áp lực time-to-market |
| **Hậu quả** | Rework massive, architecture drift, "vừa xây vừa sửa" |
| **Ví dụ SW** | Code without design doc → spaghetti code → refactor toàn bộ |
| **Ví dụ Enterprise** | Mở chi nhánh không có business plan → đóng cửa sau 6 tháng |
| **Ví dụ Construction** | Thi công không có bản vẽ → sai kích thước, sai công năng → phá làm lại |
| **Fix** | DESCRIBE là **bắt buộc**. Output tối thiểu: Architecture Diagram + Interface Contract |

---

## Nhóm 4: Vi Phạm Cross-Domain (Trụ 4)

### AP-09: Cargo Cult — Bắt Chước Không Hiểu Nguyên Lý

| Aspect | Mô tả |
|--------|-------|
| **Vi phạm** | Cross-domain learning — copy pattern mà không hiểu abstract principle |
| **Biểu hiện** | "Google dùng microservices → ta cũng dùng microservices" |
| **Nguyên nhân** | Bắt chước hình thức bề ngoài, bỏ qua quy trình 3 bước Extract→Translate→Apply |
| **Hậu quả** | Pattern không phù hợp ngữ cảnh → complexity tăng, value không tăng |
| **Ví dụ SW** | Áp dụng microservices cho team 3 người → overhead > benefit |
| **Ví dụ Enterprise** | Copy mô hình Amazon two-pizza team nhưng không có autonomy/infrastructure |
| **Ví dụ Construction** | Dùng phương pháp BIM cho nhà cấp 4 → phức tạp không cần thiết |
| **Fix** | Luôn thực hiện **3 bước**: ① Extract abstract principle → ② Translate sang ngôn ngữ miền đích → ③ Apply + đánh giá |

---

### AP-10: Domain Blindness — Một Miền Duy Nhất

| Aspect | Mô tả |
|--------|-------|
| **Vi phạm** | Trụ 4 — không bao giờ nhìn sang miền khác |
| **Biểu hiện** | Chỉ đọc sách/tài liệu trong miền mình, coi miền khác "không liên quan" |
| **Nguyên nhân** | Chuyên môn hóa sâu (silo thinking), thiếu curiosity |
| **Hậu quả** | Miss solutions đã tồn tại ở miền khác, reinvent the wheel |
| **Ví dụ SW** | Không biết circuit breaker từ EE → tự invent timeout retry complex |
| **Ví dụ Enterprise** | Không biết version control từ SW → quản lý policy bằng email |
| **Ví dụ Construction** | Không biết Kanban từ Manufacturing → quản lý VL không hiệu quả |
| **Fix** | Dùng **R2 Isomorphism Matrix** khi gặp vấn đề → nhìn sang miền khác |

---

## Nhóm 5: Vi Phạm Tính Chất (Trụ 2)

### AP-11: Structure-Only — Chỉ Nhìn Tĩnh

| Aspect | Mô tả |
|--------|-------|
| **Vi phạm** | Chỉ mô tả Tĩnh (Structure), bỏ qua Động (Behavior) và I/O (Interface) |
| **Biểu hiện** | Vẽ org chart/class diagram nhưng không mô tả luồng tương tác hay I/O contract |
| **Nguyên nhân** | Structure dễ vẽ, behavior phức tạp hơn |
| **Hậu quả** | Hệ thống "đẹp trên giấy" nhưng không hoạt động — missing runtime |
| **Ví dụ** | Org chart rõ ràng nhưng không ai biết luồng approve → bottleneck |
| **Fix** | Luôn mô tả **cả 3 tính chất** cho mọi hệ thống. Dùng Ma trận 3D (F2+F2A) |

---

### AP-12: Missing Feedback Loop — Không Có Vòng Phản Hồi

| Aspect | Mô tả |
|--------|-------|
| **Vi phạm** | Tính Động — thiết kế luồng 1 chiều, không có feedback |
| **Biểu hiện** | Output đi ra ngoài nhưng không có cơ chế đo lường / phản hồi |
| **Nguyên nhân** | Tin tưởng "build it and they will come", thiếu monitoring |
| **Hậu quả** | Không biết hệ thống hoạt động tốt hay xấu → vấn đề tích lũy |
| **Ví dụ SW** | Deploy production nhưng không có monitoring → outage mất data |
| **Ví dụ Enterprise** | Bán hàng nhưng không đo NPS → KH bỏ đi mà không biết tại sao |
| **Ví dụ Construction** | Bàn giao nhà nhưng không có kênh bảo hành → lỗi không được sửa |
| **Fix** | Mọi flow phải có **vòng phản hồi** (Wiener, 1948). Tối thiểu: measure → compare → adjust |

---

## Tổng Hợp Anti-Patterns

| # | Anti-Pattern | Nhóm | Vi phạm | Severity |
|---|-------------|------|---------|----------|
| AP-01 | Artifact-First | Paradigm | Coherence | 🔴 Critical |
| AP-02 | Implicit Paradigm | Paradigm | Coherence | 🔴 Critical |
| AP-03 | Monolith Thinking | Quan hệ | Composition-only | 🟡 High |
| AP-04 | Orphan System | Quan hệ | Missing relationships | 🟡 High |
| AP-05 | Circular Dependency | Quan hệ | Dependency loop | 🟡 High |
| AP-06 | Dependency-Order Violation | Lifecycle | BUILD order | 🔴 Critical |
| AP-07 | Missing RETIRE | Lifecycle | Lifecycle blindspot | 🟡 High |
| AP-08 | Skipping DESCRIBE | Lifecycle | Phase skip | 🔴 Critical |
| AP-09 | Cargo Cult | Cross-Domain | Mindless copy | 🟡 High |
| AP-10 | Domain Blindness | Cross-Domain | Silo thinking | 🟠 Medium |
| AP-11 | Structure-Only | Tính chất | Incomplete view | 🟠 Medium |
| AP-12 | Missing Feedback Loop | Tính chất | No feedback | 🟡 High |

---

## Cách Thêm Anti-Pattern Mới

```markdown
### AP-[NN]: [Tên Anti-Pattern]

| Aspect | Mô tả |
|--------|-------|
| **Vi phạm** | [Principle / Trụ nào?] |
| **Biểu hiện** | [Dấu hiệu nhận biết] |
| **Nguyên nhân** | [Root cause] |
| **Hậu quả** | [Impact] |
| **Ví dụ SW** | [Software example] |
| **Ví dụ Enterprise** | [Enterprise example] |
| **Ví dụ Construction** | [Construction example] |
| **Fix** | [How to fix] |
```

---

*Nguồn: MATA Framework v2.0 — Session 02*
*→ Quay lại: [README.md](../README.md) · [F0-paradigm.md](F0-paradigm.md)*
