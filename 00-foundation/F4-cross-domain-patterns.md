# F4 — Cross-Domain Pattern Library
### *Trụ 4: Isomorphism — Học pattern từ miền A áp dụng cho miền B*

---

## Tổng Quan

> **"Isomorphism là sự tồn tại của các quy luật cấu trúc, hành vi, hoặc phát triển giống nhau giữa các hệ thống thuộc các miền khác nhau."**
> — Ludwig von Bertalanffy, *General System Theory* (1968)

Đây là **trụ cột mạnh nhất** của MATA: nhận ra rằng các hệ thống khác miền chia sẻ **cùng cấu trúc sâu** (deep structure). Pattern ở miền A có thể giải quyết vấn đề ở miền B.

---

## Cơ Chế Cross-Domain Learning

```mermaid
graph LR
    A["Miền A<br/>(e.g., Software)"] -->|"① Extract"| P["Abstract Pattern<br/>(Domain-Agnostic)"]
    P -->|"② Apply"| B["Miền B<br/>(e.g., Enterprise)"]
    B -->|"① Extract"| P
    P -->|"② Apply"| A
```

### Quy trình 3 bước

1. **EXTRACT**: Quan sát pattern thành công trong miền A → Trừu tượng hóa thành nguyên lý domain-agnostic
2. **TRANSLATE**: Dịch nguyên lý sang ngôn ngữ/thuật ngữ của miền B
3. **APPLY**: Áp dụng nguyên lý đã dịch vào miền B → Đánh giá hiệu quả

---

## Thư Viện Pattern Cross-Domain

### Nhóm 1: STRUCTURAL PATTERNS — Cách tổ chức cấu trúc

#### P-S01: Single Responsibility (SRP)

| Aspect | Mô tả |
|--------|-------|
| **Nguyên lý** | Mỗi thành phần chỉ nên có MỘT lý do để thay đổi |
| **Nguồn gốc** | SOLID (Robert C. Martin), Software Engineering |

| Miền | Áp dụng |
|------|---------|
| Phần mềm | Mỗi class/service chỉ đảm nhận 1 responsibility |
| Doanh nghiệp | Mỗi phòng ban chỉ sở hữu 1 capability chính |
| Xây dựng | Mỗi hệ thống kỹ thuật (điện/nước/kết cấu) được thiết kế độc lập |

---

#### P-S02: Separation of Concerns (SoC)

| Aspect | Mô tả |
|--------|-------|
| **Nguyên lý** | Tách các mối quan tâm khác nhau thành các module riêng biệt |
| **Nguồn gốc** | Dijkstra (1974), Computer Science |

| Miền | Áp dụng |
|------|---------|
| Phần mềm | MVC: Model / View / Controller tách biệt |
| Doanh nghiệp | Front Office / Middle Office / Back Office |
| Xây dựng | Kết cấu / Điện / Nước / Hoàn thiện — thi công riêng từng hệ thống |

---

#### P-S03: Bounded Context

| Aspect | Mô tả |
|--------|-------|
| **Nguyên lý** | Mỗi ngữ cảnh có ngôn ngữ và quy tắc riêng, ranh giới rõ ràng |
| **Nguồn gốc** | DDD — Eric Evans (2003), Software Architecture |

| Miền | Áp dụng |
|------|---------|
| Phần mềm | Microservice boundary = Bounded Context |
| Doanh nghiệp | Mỗi BU có P&L riêng, terminology riêng, quy trình riêng |
| Xây dựng | Khu vực thi công riêng biệt (mỗi tổ thầu phụ 1 khu vực) |

---

#### P-S04: Layered Architecture

| Aspect | Mô tả |
|--------|-------|
| **Nguyên lý** | Tổ chức thành các tầng, mỗi tầng chỉ giao tiếp với tầng kề |
| **Nguồn gốc** | OSI Model (1984), Software Architecture |

| Miền | Áp dụng |
|------|---------|
| Phần mềm | Presentation → Business Logic → Data Access → Database |
| Doanh nghiệp | Strategy → Tactical → Operational |
| Xây dựng | Móng → Kết cấu → Hạ tầng KT → Hoàn thiện nội thất |

---

### Nhóm 2: BEHAVIORAL PATTERNS — Cách tương tác

#### P-B01: Observer / Event-Driven

| Aspect | Mô tả |
|--------|-------|
| **Nguyên lý** | Khi A thay đổi, thông báo cho tất cả B đang lắng nghe, thay vì B liên tục hỏi A |
| **Nguồn gốc** | GoF Design Patterns (1994), Software |

| Miền | Áp dụng |
|------|---------|
| Phần mềm | Event Bus, Message Queue, Pub/Sub |
| Doanh nghiệp | Email notification khi order status change, Slack alerts |
| Xây dựng | Hệ thống cảnh báo cháy tự động thông báo khi phát hiện khói |

---

#### P-B02: Circuit Breaker

| Aspect | Mô tả |
|--------|-------|
| **Nguyên lý** | Khi B liên tục fail, A ngắt kết nối tạm thời thay vì tiếp tục thử |
| **Nguồn gốc** | Electrical Engineering → Software (Michael Nygard, "Release It!" 2007) |

| Miền | Áp dụng |
|------|---------|
| Điện tử | CB / MCB ngắt mạch khi quá tải |
| Phần mềm | Circuit Breaker pattern ngắt API call khi downstream fail |
| Doanh nghiệp | Escalation Policy: tự động chuyển vấn đề lên cấp trên khi cấp dưới không giải quyết được |

---

#### P-B03: Feedback Loop

| Aspect | Mô tả |
|--------|-------|
| **Nguyên lý** | Output quay lại ảnh hưởng input → tự điều chỉnh |
| **Nguồn gốc** | Cybernetics — Wiener (1948) |

| Miền | Áp dụng |
|------|---------|
| Điều khiển | Thermostat: cảm biến → bật/tắt → kiểm tra lại |
| Phần mềm | Monitoring → Auto-scaling → Performance check |
| Doanh nghiệp | KPI Review → Process Change → KPI Review |
| Xây dựng | Nghiệm thu → Sửa chữa → Nghiệm thu lại |

---

### Nhóm 3: CREATIONAL PATTERNS — Cách tạo ra

#### P-C01: Factory Pattern

| Aspect | Mô tả |
|--------|-------|
| **Nguyên lý** | Tạo object mà không để client biết concrete class — chỉ cần interface |
| **Nguồn gốc** | GoF Design Patterns (1994), Software |

| Miền | Áp dụng |
|------|---------|
| Phần mềm | `PaymentFactory.create("stripe")` → trả về `StripePayment` |
| Doanh nghiệp | Phòng HR tuyển dụng: hiring manager chỉ nêu yêu cầu, HR tìm candidate phù hợp |
| Xây dựng | Nhà thầu chính chỉ nêu spec, nhà thầu phụ tìm vật liệu phù hợp |

---

#### P-C02: Template Method

| Aspect | Mô tả |
|--------|-------|
| **Nguyên lý** | Định nghĩa skeleton của algorithm, để subclass override các bước cụ thể |
| **Nguồn gốc** | GoF Design Patterns (1994), Software |

| Miền | Áp dụng |
|------|---------|
| Phần mềm | Abstract class với method: `init()` → `process()` → `cleanup()` |
| Doanh nghiệp | SOP (Standard Operating Procedure) với các bước chuẩn, nhưng cho phép customize |
| Xây dựng | Quy trình thi công chuẩn với chỗ linh hoạt theo thực tế hiện trường |

---

### Nhóm 4: GOVERNANCE PATTERNS — Cách quản trị

#### P-G01: Conway's Law

| Aspect | Mô tả |
|--------|-------|
| **Nguyên lý** | Cấu trúc hệ thống do tổ chức tạo ra sẽ phản ánh cấu trúc giao tiếp của tổ chức đó |
| **Nguồn gốc** | Melvin Conway (1967) |

| Miền | Áp dụng |
|------|---------|
| Software → Enterprise | Kiến trúc microservice yêu cầu team structure tương ứng |
| Enterprise → Software | Org chart silo → Software monolith silo |
| **Inverse Conway** | Muốn software architecture mới? → Thay đổi org structure trước |

---

#### P-G02: Viable System Model (VSM)

| Aspect | Mô tả |
|--------|-------|
| **Nguyên lý** | Mọi hệ thống "sống được" (viable) cần 5 chức năng: Operations, Coordination, Control, Intelligence, Policy |
| **Nguồn gốc** | Stafford Beer (1972), Management Cybernetics |

| # | Chức năng | Phần mềm | Doanh nghiệp |
|---|----------|---------|---------------|
| S1 | Operations | Microservices (core business logic) | Business Units |
| S2 | Coordination | Service Mesh / API Gateway | HR, Internal Comms |
| S3 | Control | Monitoring + Alerting (Grafana, PagerDuty) | Management, KPI Reviews |
| S4 | Intelligence | Product Analytics, A/B Testing | R&D, Market Research, Strategy |
| S5 | Policy | Architecture Decision Records (ADRs) | Board of Directors, Vision |

> **Recursive structure**: Mỗi S1 unit tự nó cũng là một viable system với S1-S5 bên trong. Đây là isomorphism ở mức fractal.

---

#### P-G03: Dependency Inversion

| Aspect | Mô tả |
|--------|-------|
| **Nguyên lý** | Phụ thuộc vào abstraction, không phụ thuộc vào implementation cụ thể |
| **Nguồn gốc** | SOLID-D — Robert C. Martin, Software Engineering |

| Miền | Áp dụng |
|------|---------|
| Phần mềm | Depend on interface `IPayment`, not `StripePayment` |
| Doanh nghiệp | Contract dựa trên SLA (abstraction), không gắn chặt nhà cung cấp cụ thể |
| Xây dựng | Spec vật liệu theo tiêu chuẩn (TCVN), không chỉ định brand cụ thể |

---

#### P-G04: Version Control

| Aspect | Mô tả |
|--------|-------|
| **Nguyên lý** | Mọi thay đổi được track, có thể rollback, có history |
| **Nguồn gốc** | Software (Git, SVN) |

| Miền | Áp dụng |
|------|---------|
| Phần mềm | Git: branch, commit, merge, tag |
| Doanh nghiệp | Document versioning, Policy versioning, Contract amendments |
| Xây dựng | As-built drawings (bản vẽ hoàn công) = "commit" sau khi xây xong |
| Pháp luật | Amendments to laws = "git diff" giữa phiên bản cũ và mới |

---

## Cách Thêm Pattern Mới

Khi phát hiện pattern mới, thêm vào thư viện theo format:

```markdown
#### P-[X][NN]: [Pattern Name]

| Aspect | Mô tả |
|--------|-------|
| **Nguyên lý** | [1 câu mô tả nguyên lý] |
| **Nguồn gốc** | [Tác giả, Năm, Miền gốc] |

| Miền | Áp dụng |
|------|---------|
| [Miền 1] | [Cách áp dụng] |
| [Miền 2] | [Cách áp dụng] |
| [Miền 3] | [Cách áp dụng] |
```

Ký hiệu nhóm:
- `P-S`: Structural Pattern
- `P-B`: Behavioral Pattern
- `P-C`: Creational Pattern
- `P-G`: Governance Pattern

---

*Nguồn: Bertalanffy (1968), GoF (1994), Evans DDD (2003), Beer VSM (1972), Conway (1967), Martin SOLID*
*→ Quay lại: [README.md](../README.md)*
