# F3 — 6 Giai Đoạn Vòng Đời Của Hệ Thống
### *Trụ 3: Lifecycle phổ quát cho mọi hệ thống nhân tạo*

---

## Tổng Quan

Mọi hệ thống nhân tạo (human-made system) đều đi qua **6 giai đoạn** trong vòng đời. Mô hình này dựa trên ISO/IEC/IEEE 15288:2023 — tiêu chuẩn quốc tế duy nhất cho lifecycle processes của human-made systems — và được điều chỉnh cho phù hợp với MATA framework.

```mermaid
graph LR
    P1["① IDEATE<br/>Why?"] --> P2["② DESCRIBE<br/>What?"]
    P2 --> P3["③ BUILD<br/>How?"]
    P3 --> P4["④ RUN<br/>Operate"]
    P4 --> P5["⑤ EVOLVE<br/>Improve"]
    P5 -->|"v2.0"| P1
    P4 --> P6["⑥ RETIRE<br/>End of Life"]
    
    style P6 fill:#ff6b6b,color:#fff
```

---

## So Sánh Với ISO 15288

| MATA (6 giai đoạn) | ISO 15288 (6 giai đoạn) | Mapping |
|---------------------|------------------------|---------|
| ① IDEATE | Concept | ✅ 1:1 |
| ② DESCRIBE | Development (Analysis + Design) | ✅ 1:1 |
| ③ BUILD | Production | ✅ 1:1 |
| ④ RUN | Utilization + Support | ≈ MATA gộp 2 thành 1 |
| ⑤ EVOLVE | — (không có riêng) | 🆕 MATA bổ sung |
| ⑥ RETIRE | Retirement | ✅ 1:1 |

> **Khác biệt chính**: MATA tách riêng **EVOLVE** (cải tiến → phiên bản mới) không có trong ISO 15288. ISO coi evolution là một vòng lặp quay lại Concept, nhưng MATA muốn nhấn mạnh đây là giai đoạn có phương pháp luận riêng.

---

## ① IDEATE — Ý Tưởng & Tại Sao

> **"Tại sao hệ thống này cần tồn tại? Nó giải quyết vấn đề gì?"**

### Mục đích
- Xác định **problem/opportunity** mà hệ thống sẽ giải quyết
- Trả lời câu hỏi **"WHY?"**
- Thiết lập **vision** và **scope** ban đầu

### Input → Output

| Aspect | Mô tả |
|--------|-------|
| **Input** | Vấn đề / Cơ hội / Nhu cầu / Pain Point |
| **Output** | Vision Statement, Requirements, Business Case, Feasibility |

### So sánh cross-domain

| Miền | Artifacts ở giai đoạn IDEATE |
|------|------------------------------|
| Phần mềm | PRD (Product Requirements Document), User Stories, Problem Statement |
| Doanh nghiệp | Business Plan, Market Analysis, SWOT, Feasibility Study |
| Xây dựng | Khảo sát hiện trạng, Yêu cầu chủ nhà, Phương án sơ bộ |

### Quan hệ được thiết lập
- **⑤ Dependency**: Xác định hệ thống mới sẽ phụ thuộc những hệ thống nào đã tồn tại

### Sequence Diagram mẫu
```mermaid
sequenceDiagram
    participant S as Stakeholder
    participant A as Analyst
    participant D as Decision Maker

    S->>A: Describe problem / need
    A->>A: Analyze feasibility
    A->>D: Present business case
    D->>D: Evaluate ROI / Risk
    D-->>A: Approve / Reject / Modify
    A-->>S: Confirmed vision & scope
    
    Note over S,D: Gate: GO / NO-GO decision
```

---

## ② DESCRIBE — Phân Tích & Thiết Kế

> **"Hệ thống sẽ trông như thế nào? Blueprint trước khi xây."**

### Mục đích
- Chuyển **requirements** thành **architecture/design**
- Trả lời câu hỏi **"WHAT?"** — hệ thống sẽ bao gồm những gì
- Tạo **blueprint** đầy đủ trước khi bước vào BUILD

### Input → Output

| Aspect | Mô tả |
|--------|-------|
| **Input** | Requirements, Vision from IDEATE |
| **Output** | Architecture, Design Specs, Interface Contracts, Cost Estimate |

### So sánh cross-domain

| Miền | Artifacts ở giai đoạn DESCRIBE |
|------|-------------------------------|
| Phần mềm | System Design Doc, C4 Diagrams, API Spec (OpenAPI), DB Schema, Class Diagram |
| Doanh nghiệp | Org Design, Process Design, SIPOC Master, Job Descriptions, Budget Plan |
| Xây dựng | Bản vẽ kiến trúc, Bản vẽ kết cấu, Dự toán, Phương án thi công |

### Quan hệ được thiết lập
- **① Composition**: Thiết kế cấu trúc bên trong (component breakdown)
- **⑦ Realization**: Định nghĩa interface/contract mà implementation sẽ phải tuân theo

### Sequence Diagram mẫu
```mermaid
sequenceDiagram
    participant R as Requirements
    participant Arch as Architect / Designer
    participant Review as Review Board

    R->>Arch: Input requirements
    Arch->>Arch: Decompose into subsystems
    Arch->>Arch: Define interfaces between subsystems
    Arch->>Arch: Create architecture diagram (C4)
    Arch->>Review: Present design
    Review-->>Arch: Feedback / Approve
    
    Note over R,Review: Gate: Design Review approval
```

---

## ③ BUILD — Xây Dựng

> **"Phân rã thiết kế thành unit components độc lập và lắp ráp."**

### Mục đích
- Hiện thực hóa **design** thành **hệ thống thực**
- Trả lời câu hỏi **"HOW?"**
- **Phân rã** (decompose) → **Xây dựng từng phần** (build units) → **Lắp ráp** (integrate)

### Input → Output

| Aspect | Mô tả |
|--------|-------|
| **Input** | Design Specs, Architecture from DESCRIBE |
| **Output** | Hệ thống hoàn chỉnh (chưa chạy production), Test Results |

### Quy trình BUILD cốt lõi

```mermaid
graph LR
    D["Design"] --> DEC["Decompose<br/>Phân rã"]
    DEC --> U1["Unit 1"]
    DEC --> U2["Unit 2"]
    DEC --> U3["Unit N"]
    U1 --> INT["Integrate<br/>Lắp ráp"]
    U2 --> INT
    U3 --> INT
    INT --> VV["Verify &<br/>Validate"]
    VV --> SYS["Complete<br/>System"]
```

### So sánh cross-domain

| Miền | Hoạt động BUILD |
|------|-----------------|
| Phần mềm | Code → Unit Test → Compile → Integration Test → Package (Docker image) |
| Doanh nghiệp | Tuyển dụng → Đào tạo → Setup phòng ban → Trial run → Soft launch |
| Xây dựng | Mua vật liệu → Thi công từng hạng mục → Nghiệm thu từng phần → Hoàn thiện |

### Quan hệ được thiết lập
- **⑥ Genesis**: Quá trình BUILD chính là lúc hệ thống Creator **SINH** ra hệ thống Product
- **① Composition**: Các unit component được **lắp ráp** vào hệ thống tổng

### Sequence Diagram mẫu
```mermaid
sequenceDiagram
    participant PM as Builder / PM
    participant U1 as Unit Builder 1
    participant U2 as Unit Builder 2
    participant QA as Quality Assurance

    PM->>U1: Build Unit 1 (from design spec)
    PM->>U2: Build Unit 2 (from design spec)
    U1-->>PM: Unit 1 complete
    U2-->>PM: Unit 2 complete
    PM->>PM: Integrate Unit 1 + Unit 2
    PM->>QA: Request verification
    QA->>QA: Run tests / inspection
    QA-->>PM: Pass / Fail
    
    Note over PM,QA: Gate: Build Verification
```

---

## ④ RUN — Vận Hành

> **"Khởi động hệ thống và duy trì hoạt động ổn định."**

### Mục đích
- Đưa hệ thống vào **hoạt động production** phục vụ mục đích ban đầu
- Bao gồm cả **maintenance/support** (gộp Support stage của ISO 15288)
- Trả lời câu hỏi **"OPERATE & MAINTAIN"**

### Input → Output

| Aspect | Mô tả |
|--------|-------|
| **Input** | Complete System from BUILD |
| **Output** | Hệ thống đang vận hành + Metrics / KPIs + Maintenance logs |

### So sánh cross-domain

| Miền | Hoạt động RUN |
|------|---------------|
| Phần mềm | Deploy → Run → Monitor → Alert → Incident Response → Patching |
| Doanh nghiệp | Khai trương → Hoạt động daily → KPI Review → Staff Rotation → Process Fix |
| Xây dựng | Bàn giao → Sử dụng → Bảo trì định kỳ → Sửa chữa nhỏ |

### Quan hệ được thiết lập
- **④ Peer Interaction**: Trong runtime, hệ thống tương tác với các hệ thống ngang hàng

### Sequence Diagram mẫu — Vòng lặp vận hành
```mermaid
sequenceDiagram
    participant User as User / Customer
    participant Sys as System (Running)
    participant Mon as Monitor / SRE
    participant Maint as Maintenance

    loop Daily Operations
        User->>Sys: Use system
        Sys-->>User: Deliver value
        Sys->>Mon: Emit metrics
        Mon->>Mon: Check health
    end
    
    alt Issue Detected
        Mon->>Maint: Alert!
        Maint->>Sys: Fix / Patch
        Maint-->>Mon: Issue resolved
    end
```

---

## ⑤ EVOLVE — Cải Tiến & Phiên Bản Mới

> **"Nâng cấp hệ thống dựa trên feedback, tạo phiên bản tốt hơn."**

### Mục đích
- Thu thập **feedback** và **metrics** từ giai đoạn RUN
- Xác định **pain points**, **technical debt**, **new opportunities**
- Tạo **phiên bản mới** (v2.0) → quay lại IDEATE

### Input → Output

| Aspect | Mô tả |
|--------|-------|
| **Input** | Feedback, Metrics, Pain Points, New Requirements from RUN |
| **Output** | Improved System v2.0 (triggers new IDEATE cycle) |

### So sánh cross-domain

| Miền | Hoạt động EVOLVE |
|------|-------------------|
| Phần mềm | Refactoring, Tech Debt reduction, Architecture Migration, Major version |
| Doanh nghiệp | Tái cơ cấu, Digital Transformation, M&A, New Market Entry |
| Xây dựng | Cải tạo, Nâng cấp, Mở rộng diện tích, Thay đổi công năng |

### Quan hệ được thiết lập
- **③ Generalization**: System v2.0 **kế thừa** từ System v1.0

### Vòng lặp EVOLVE → IDEATE
```mermaid
graph LR
    RUN["④ RUN"] -->|"Feedback"| EVOLVE["⑤ EVOLVE"]
    EVOLVE -->|"New requirements"| IDEATE["① IDEATE (v2.0)"]
    IDEATE --> DESCRIBE["② DESCRIBE (v2.0)"]
    DESCRIBE --> BUILD["③ BUILD (v2.0)"]
    BUILD --> RUN2["④ RUN (v2.0)"]
    
    style EVOLVE fill:#ffd43b,color:#000
```

> **Đây chính là PDCA (Plan-Do-Check-Act) ở mức hệ thống toàn bộ.**

---

## ⑥ RETIRE — Khai Tử

> **"Mọi hệ thống đều có ngày kết thúc. Khai tử có phương pháp."**

### Mục đích
- Kết thúc vòng đời hệ thống một cách **có kiểm soát**
- Bảo toàn dữ liệu/tri thức
- Tách các thành phần tái sử dụng được

### Input → Output

| Aspect | Mô tả |
|--------|-------|
| **Input** | Decision to retire (from RUN or EVOLVE) |
| **Output** | Archived data/knowledge, Salvaged components, Shutdown report |

### So sánh cross-domain

| Miền | Hoạt động RETIRE |
|------|-------------------|
| Phần mềm | EOL announcement → Data migration → API sunset → Infrastructure decommission |
| Doanh nghiệp | Giải thể → Thanh lý tài sản → Bàn giao nghĩa vụ → Đóng pháp nhân |
| Xây dựng | Phá dỡ → Thu hồi vật liệu tái sử dụng → San lấp → Xử lý môi trường |

### Quan hệ bị ảnh hưởng
- **② Aggregation → dismantled**: Các thành phần tái sử dụng được **tách ra** khỏi hệ thống
- **⑤ Dependency**: Các hệ thống phụ thuộc vào hệ thống bị retire phải **migration**

### Sequence Diagram mẫu
```mermaid
sequenceDiagram
    participant DM as Decision Maker
    participant Sys as System (to Retire)
    participant Dep as Dependent Systems
    participant Archive as Archive / Salvage

    DM->>Sys: Announce retirement
    DM->>Dep: Migration notice
    Dep->>Dep: Migrate to alternatives
    Dep-->>DM: Migration complete
    Sys->>Archive: Export data / knowledge
    Sys->>Archive: Salvage reusable components
    Sys->>Sys: Shutdown
    Archive-->>DM: Retirement report
    
    Note over DM,Archive: System lifecycle ends
```

---

## Tóm Tắt: Mỗi Giai Đoạn Trả Lời 1 Câu Hỏi

| # | Giai đoạn | Câu hỏi | Quan hệ kích hoạt |
|---|-----------|---------|-------------------|
| ① | IDEATE | **WHY?** Tại sao cần hệ thống này? | Dependency |
| ② | DESCRIBE | **WHAT?** Hệ thống sẽ gồm những gì? | Composition, Realization |
| ③ | BUILD | **HOW?** Xây dựng thế nào? | Genesis, Composition |
| ④ | RUN | **OPERATE** Vận hành & bảo trì | Peer Interaction |
| ⑤ | EVOLVE | **IMPROVE** Cải tiến → v2.0 | Generalization |
| ⑥ | RETIRE | **END** Khai tử có kiểm soát | Aggregation (dismantle) |

---

*Nguồn: ISO/IEC/IEEE 15288:2023, INCOSE SE Handbook v5, Deming PDCA*
*→ Quay lại: [README.md](../README.md)*
