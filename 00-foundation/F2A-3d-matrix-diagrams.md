# F2A — Ma Trận 3D: Sequence Diagrams Chi Tiết
### *18 diagrams cho 6 Giai đoạn × 3 Tính chất*

---

> **Cách đọc**: Mỗi ô = 1 sequence diagram domain-agnostic + bảng ví dụ 3 miền. Diagram dùng tên generic (Component, Stakeholder) — reader áp dụng vào miền cụ thể qua bảng bên dưới.
>
> **Liên kết**: Document này bổ sung cho [F2-three-properties.md §Ma Trận 3D](F2-three-properties.md#ma-trận-3d-tính-chất--giai-đoạn--loại-hệ-thống).

---

## ① IDEATE — Tại sao hệ thống cần tồn tại?

### IDEATE × Tĩnh: Stakeholder Mapping

Xác định ai/cái gì liên quan đến hệ thống.

```mermaid
sequenceDiagram
    participant Init as Initiator
    participant An as Analyst
    participant SM as Stakeholder Map

    Init->>An: Describe problem / opportunity
    An->>An: Identify stakeholders
    An->>SM: Map: Who has interest?
    An->>SM: Map: Who has influence?
    An->>SM: Map: Who is affected?
    SM-->>An: Stakeholder Map v1
    An->>Init: Review map completeness
    Init-->>An: Confirm / Add missing

    Note over Init,SM: Output: Complete Stakeholder Map
```

| Miền | Stakeholders xác định | Artifact |
|------|----------------------|----------|
| 💻 SW | Users, Dev Team, Product Owner, Ops, Security | Stakeholder Register |
| 🏢 Enterprise | Board, Employees, Customers, Regulators, Investors | Stakeholder Analysis Matrix |
| 🏗️ Construction | Chủ nhà, KTV, QL, Thầu, NCC VL, Hàng xóm, QLXD | Danh sách bên liên quan |

---

### IDEATE × Động: Problem Flow Analysis

Phân tích dòng chảy của vấn đề — vấn đề lan truyền thế nào?

```mermaid
sequenceDiagram
    participant S as Stakeholder
    participant An as Analyst
    participant PF as Problem Flow

    S->>An: Report pain point
    An->>An: Ask "Why?" (Root Cause)
    An->>PF: Trace: Where does problem start?
    An->>PF: Trace: How does it propagate?
    An->>PF: Trace: What is the impact?
    PF-->>An: Cause-Effect Chain
    An->>An: Identify leverage points
    An-->>S: Problem statement + scope

    Note over S,PF: Output: Problem Flow Map (Cause → Effect)
```

| Miền | Problem | Flow |
|------|---------|------|
| 💻 SW | Response time > 5s | User → WebApp → API → DB (slow query) → cascade timeout |
| 🏢 Enterprise | Revenue declining | Market shift → Outdated product → Customer churn → Revenue ↓ |
| 🏗️ Construction | Mái dột khi mưa | Kèo gỗ mục → Tôn lỏng → Nước vào → Trần ẩm → Tường nấm mốc |

---

### IDEATE × Giao diện: Needs Discovery

Phát hiện nhu cầu input/output từ bên ngoài.

```mermaid
sequenceDiagram
    participant Ext as External Actor
    participant An as Analyst
    participant ND as Needs Document

    An->>Ext: What do you need from this system?
    Ext-->>An: Desired outputs (wish list)
    An->>Ext: What can you provide to this system?
    Ext-->>An: Available inputs
    An->>ND: Record: Needs vs Wants vs Nice-to-have
    An->>ND: Record: Constraints (budget, time, regulation)
    ND-->>An: Prioritized requirements

    Note over Ext,ND: Output: Requirements with priority
```

| Miền | Needs (Output mong muốn) | Constraints |
|------|--------------------------|-------------|
| 💻 SW | Fast response, accurate data, uptime 99.9% | Budget, team size, tech stack |
| 🏢 Enterprise | Revenue growth, customer satisfaction, compliance | Market, regulation, capital |
| 🏗️ Construction | Nhà chắc chắn, chống bão, đẹp, ngân sách 150M | PA-A/B/C, thời tiết, pháp lý |

---

## ② DESCRIBE — Hệ thống trông như thế nào?

### DESCRIBE × Tĩnh: Architecture Design

Thiết kế cấu trúc bên trong.

```mermaid
sequenceDiagram
    participant Req as Requirements
    participant Arch as Architect
    participant Rev as Review Board

    Req->>Arch: Input: prioritized requirements
    Arch->>Arch: Decompose into subsystems
    Arch->>Arch: Define relationships (Composition/Aggregation)
    Arch->>Arch: Define hierarchy (C4 L1→L2→L3)
    Arch->>Arch: Identify dependencies
    Arch->>Rev: Present architecture diagram
    Rev->>Rev: Check: complete? consistent? feasible?
    Rev-->>Arch: Approve / Request changes

    Note over Req,Rev: Output: Architecture Blueprint (C4 Diagram)
```

| Miền | Decomposition | Diagram |
|------|--------------|---------|
| 💻 SW | WebApp + API + DB + MQ + Worker | C4 Container Diagram |
| 🏢 Enterprise | Sales + Ops + Finance + HR + IT | Org Design Chart |
| 🏗️ Construction | 9 hạng mục + dependency graph | Bản vẽ kết cấu + mặt bằng |

---

### DESCRIBE × Động: Process Flow Design

Thiết kế luồng tương tác bên trong.

```mermaid
sequenceDiagram
    participant Arch as Architect
    participant PF as Process Flow
    participant Sim as Simulation

    Arch->>PF: Define main flow (happy path)
    Arch->>PF: Define error flows (alt paths)
    Arch->>PF: Define feedback loops
    PF-->>Arch: Process Flow v1
    Arch->>Sim: Walk through flow mentally
    Sim->>Sim: Check: bottleneck? deadlock? loop?
    Sim-->>Arch: Issues found / OK
    Arch->>PF: Refine flow

    Note over Arch,Sim: Output: Process Flow Diagram (BPMN/Sequence)
```

| Miền | Main Flow | Diagram Type |
|------|-----------|--------------|
| 💻 SW | User registration: Form → Validate → Save → Email | Sequence Diagram |
| 🏢 Enterprise | Order-to-Cash: Order → Produce → Ship → Invoice → Pay | BPMN Diagram |
| 🏗️ Construction | Thi công: Móng → KC → Mái → Tường → Điện/Nước → HT | Gantt + Flowchart |

---

### DESCRIBE × Giao diện: Contract Specification

Định nghĩa contract/protocol giữa hệ thống và bên ngoài.

```mermaid
sequenceDiagram
    participant Arch as Architect
    participant ExtA as External A (Supplier)
    participant ExtB as External B (Customer)
    participant Spec as Contract Spec

    Arch->>ExtA: What format do you provide input?
    ExtA-->>Spec: Input Contract: format, schema, SLA
    Arch->>ExtB: What format do you expect output?
    ExtB-->>Spec: Output Contract: format, frequency, quality
    Arch->>Spec: Define error handling protocol
    Arch->>Spec: Define versioning strategy
    Spec-->>Arch: Complete Interface Specification

    Note over Arch,Spec: Output: API Spec / SLA / Bản vẽ đấu nối
```

| Miền | Input Contract | Output Contract |
|------|---------------|----------------|
| 💻 SW | OpenAPI Spec (JSON schema, status codes) | Response format, error codes, rate limits |
| 🏢 Enterprise | SLA với nhà cung cấp, Purchase Order format | Invoice format, Delivery SLA |
| 🏗️ Construction | Spec vật liệu (TCVN), đơn đặt hàng | Bản vẽ hoàn công, biên bản bàn giao |

---

## ③ BUILD — Xây dựng hệ thống

### BUILD × Tĩnh: Component Assembly

Lắp ráp các thành phần thành hệ thống tổng.

```mermaid
sequenceDiagram
    participant PM as Builder/PM
    participant U1 as Unit Builder 1
    participant U2 as Unit Builder 2
    participant INT as Integrator
    participant QA as Quality Check

    PM->>U1: Build Unit 1 (from spec)
    PM->>U2: Build Unit 2 (from spec)
    U1-->>PM: Unit 1 complete ✅
    U2-->>PM: Unit 2 complete ✅
    PM->>INT: Assemble Unit 1 + Unit 2
    INT->>INT: Connect interfaces
    INT->>INT: Verify connections
    INT->>QA: Request integration check
    QA-->>PM: Assembly verified ✅

    Note over PM,QA: Output: Assembled System (not yet live)
```

| Miền | Unit 1 | Unit 2 | Integration |
|------|--------|--------|-------------|
| 💻 SW | Frontend (React) | Backend (Node.js) | API integration test |
| 🏢 Enterprise | Sales team recruited | IT systems setup | Team uses CRM for first time |
| 🏗️ Construction | Kết cấu hoàn thành | Mái lợp xong | Kiểm tra lắp kèo + tôn lên kết cấu |

---

### BUILD × Động: Build Sequence

Trình tự thi công/xây dựng theo dependency order.

```mermaid
sequenceDiagram
    participant PM as Builder/PM
    participant D as Dependency Resolver
    participant B1 as Build Phase 1
    participant B2 as Build Phase 2
    participant B3 as Build Phase 3
    participant V as Verifier

    PM->>D: What can be built first?
    D-->>PM: Phase 1 (no dependencies)
    PM->>B1: Build foundation components
    B1-->>V: Verify phase 1
    V-->>PM: Phase 1 OK ✅
    
    PM->>D: What's unblocked now?
    D-->>PM: Phase 2 (depends on phase 1)
    PM->>B2: Build dependent components
    B2-->>V: Verify phase 2
    V-->>PM: Phase 2 OK ✅
    
    PM->>B3: Build final components
    B3-->>V: Verify phase 3
    V-->>PM: Phase 3 OK ✅

    Note over PM,V: Output: Build complete in dependency order
```

| Miền | Phase 1 | Phase 2 | Phase 3 |
|------|---------|---------|---------|
| 💻 SW | Core libraries, DB schema | Services, API endpoints | UI, E2E tests |
| 🏢 Enterprise | Core team, Legal setup | Hire dept heads, Office | Train staff, Pilot |
| 🏗️ Construction | Móng → Kết cấu | Mái → Tường → Sàn | Điện → Nước → Hoàn thiện |

---

### BUILD × Giao diện: Integration Testing

Kiểm tra hệ thống giao tiếp đúng với bên ngoài.

```mermaid
sequenceDiagram
    participant Sys as System (Built)
    participant TE as Test Environment
    participant ExtA as External A (Mock)
    participant ExtB as External B (Mock)

    Sys->>TE: Deploy to test environment
    TE->>ExtA: Send test input
    ExtA-->>Sys: Mock response
    Sys->>Sys: Process input
    Sys->>ExtB: Send output
    ExtB-->>TE: Verify output format + content
    TE->>TE: Compare: actual vs expected
    TE-->>Sys: Integration test result

    Note over Sys,ExtB: Output: Integration Test Report (Pass/Fail)
```

| Miền | Test Input | Test Output | Method |
|------|-----------|-------------|--------|
| 💻 SW | Mock HTTP request | Expected JSON response | Jest, Cypress |
| 🏢 Enterprise | Simulated customer order | Expected delivery + invoice | Pilot program |
| 🏗️ Construction | Đấu nối điện EVN (thử) | Kiểm tra ELCB ngắt khi chạm | Thử nghiệm + nghiệm thu |

---

## ④ RUN — Vận hành hệ thống

### RUN × Tĩnh: Deployment Topology

Cấu trúc hệ thống đang chạy (khác với cấu trúc thiết kế).

```mermaid
sequenceDiagram
    participant Op as Operator
    participant Sys as System
    participant Mon as Monitor

    Op->>Sys: Deploy / Activate system
    Sys->>Sys: Initialize all components
    Sys->>Mon: Register health checks
    Mon->>Sys: Poll: Component A alive?
    Sys-->>Mon: Component A: OK ✅
    Mon->>Sys: Poll: Component B alive?
    Sys-->>Mon: Component B: OK ✅
    Mon-->>Op: Deployment topology map (all green)

    Note over Op,Mon: Output: Live Topology Dashboard
```

| Miền | Topology | Monitor |
|------|----------|---------|
| 💻 SW | K8s cluster: 3 pods API + 2 pods Worker + 1 DB | Prometheus, Grafana |
| 🏢 Enterprise | 5 BU × 3 offices × N employees | Org chart + headcount dashboard |
| 🏗️ Construction | Nhà hoàn thiện: 9 hệ thống KT đều hoạt động | Camera, bảo trì định kỳ |

---

### RUN × Động: Runtime Operations

Vòng lặp vận hành hàng ngày.

```mermaid
sequenceDiagram
    participant User as User/Customer
    participant Sys as System (Running)
    participant Mon as Monitor
    participant Maint as Maintenance

    loop Daily Operations
        User->>Sys: Use system
        Sys-->>User: Deliver value
        Sys->>Mon: Emit metrics / signals
        Mon->>Mon: Check: within thresholds?
    end

    alt Issue Detected
        Mon->>Maint: Alert! Threshold breached
        Maint->>Sys: Diagnose problem
        Maint->>Sys: Apply fix / patch
        Maint-->>Mon: Issue resolved
    else All Normal
        Mon->>Mon: Log: healthy ✅
    end

    Note over User,Maint: Output: Stable operations + maintenance log
```

| Miền | Daily Op | Issue Example | Fix |
|------|----------|--------------|-----|
| 💻 SW | Users access app, API serves requests | Memory leak → OOM | Restart pod, fix code |
| 🏢 Enterprise | Staff works, customers served | Revenue drops 20% | Investigate, adjust pricing |
| 🏗️ Construction | Gia đình sử dụng nhà | Ống nước bị rò | Gọi thầu sửa theo bảo hành |

---

### RUN × Giao diện: Monitoring I/O

Theo dõi input/output giữa hệ thống và bên ngoài.

```mermaid
sequenceDiagram
    participant Ext as External World
    participant Sys as System
    participant IO as I/O Monitor
    participant Alert as Alert System

    Ext->>Sys: Input stream
    Sys->>IO: Log: input received (type, size, source)
    Sys-->>Ext: Output stream
    Sys->>IO: Log: output sent (type, size, destination)
    IO->>IO: Calculate: throughput, error rate, latency
    
    alt Anomaly detected
        IO->>Alert: Input spike / Output failure
        Alert-->>Ext: Degradation notice
    end

    Note over Ext,Alert: Output: I/O Metrics Dashboard
```

| Miền | Input monitored | Output monitored | Alert |
|------|----------------|-----------------|-------|
| 💻 SW | HTTP requests/sec, payload size | Response time, error rate | PagerDuty alert |
| 🏢 Enterprise | Orders received, complaints logged | Products shipped, revenue | KPI dashboard alert |
| 🏗️ Construction | Điện tiêu thụ (kWh), nước (m³) | Tiện nghi sử dụng | Hóa đơn cao bất thường |

---

## ⑤ EVOLVE — Cải tiến hệ thống

### EVOLVE × Tĩnh: Diff Analysis

So sánh cấu trúc cũ vs mới.

```mermaid
sequenceDiagram
    participant An as Analyst
    participant V1 as System v1 (Current)
    participant V2 as System v2 (Proposed)
    participant Diff as Diff Report

    An->>V1: Extract current structure
    An->>V2: Design proposed structure
    An->>Diff: Compare: What changed?
    Diff->>Diff: Added components
    Diff->>Diff: Removed components
    Diff->>Diff: Modified components
    Diff->>Diff: Changed relationships
    Diff-->>An: Structural diff report
    An->>An: Assess: impact, risk, effort

    Note over An,Diff: Output: Architecture Diff + Impact Assessment
```

| Miền | v1 (Before) | v2 (After) | Diff |
|------|------------|-----------|------|
| 💻 SW | Monolith 3-layer | Microservices 5-service | + API Gateway, + Message Queue, − Shared DB |
| 🏢 Enterprise | 3 departments | 5 departments + 2 BUs | + Digital, + Innovation, restructured Sales |
| 🏗️ Construction | Nhà cấp 4 cũ (System A) | Nhà cải tạo (System B) | + Kèo chống bão, + ELCB, thay mái, sửa tường |

---

### EVOLVE × Động: Migration Flow

Trình tự chuyển đổi từ v1 sang v2.

```mermaid
sequenceDiagram
    participant PM as Migration Lead
    participant V1 as System v1 (Running)
    participant Mig as Migration Process
    participant V2 as System v2 (Target)
    participant User as Users

    PM->>User: Announce: migration planned
    PM->>Mig: Prepare migration scripts / plan
    PM->>V1: Backup current state
    V1-->>Mig: State snapshot saved
    
    PM->>Mig: Execute migration (phased)
    Mig->>V2: Deploy v2 (partial)
    Mig->>V2: Migrate data / state
    V2-->>Mig: Migration verified ✅
    
    PM->>User: Switch to v2
    PM->>V1: Decommission v1 (keep backup)

    Note over PM,User: Output: System v2 live, v1 archived
```

| Miền | Migration | Strategy |
|------|-----------|----------|
| 💻 SW | DB migration + new API endpoints + feature flags | Blue-green / Canary deployment |
| 🏢 Enterprise | Tái cơ cấu phòng ban + retrain staff | Phased: pilot → regional → full |
| 🏗️ Construction | Cải tạo theo giai đoạn (mái trước → tường → điện/nước) | Gia đình tạm di chuyển hoặc thi công từng khu |

---

### EVOLVE × Giao diện: Changelog Communication

Thông báo thay đổi cho bên ngoài.

```mermaid
sequenceDiagram
    participant PM as Change Lead
    participant CL as Changelog
    participant ExtA as External User A
    participant ExtB as External Partner B

    PM->>CL: Document: what changed, when, why
    PM->>CL: Document: breaking changes (if any)
    PM->>CL: Document: new features / capabilities
    CL-->>PM: Changelog published
    PM->>ExtA: Notify: v2 available, changes summary
    PM->>ExtB: Notify: API changes, migration guide
    ExtA-->>PM: Acknowledged
    ExtB-->>PM: Integration updated

    Note over PM,ExtB: Output: Changelog + Migration Guide sent
```

| Miền | Changelog | Breaking Change Example |
|------|-----------|------------------------|
| 💻 SW | CHANGELOG.md, release notes | Deprecated API endpoint, new auth required |
| 🏢 Enterprise | Internal memo, town hall | Dept restructured, new reporting lines |
| 🏗️ Construction | Bản vẽ hoàn công (as-built) khác bản thiết kế | Thay đổi bố trí phòng do phát hiện vấn đề kết cấu |

---

## ⑥ RETIRE — Khai tử hệ thống

### RETIRE × Tĩnh: Salvage Inventory

Kiểm kê thành phần tái sử dụng được.

```mermaid
sequenceDiagram
    participant DM as Decision Maker
    participant Inv as Inventory Analyst
    participant Sal as Salvage List
    participant Waste as Waste Disposal

    DM->>Inv: System retiring — assess components
    Inv->>Inv: Classify: Reusable / Recyclable / Waste
    Inv->>Sal: List reusable components
    Inv->>Waste: List waste for disposal
    Sal-->>DM: Salvage report (N components recoverable)
    Waste-->>DM: Disposal plan + cost
    DM->>DM: Decide: recover vs. dispose

    Note over DM,Waste: Output: Salvage Inventory + Disposal Plan
```

| Miền | Reusable | Waste |
|------|----------|-------|
| 💻 SW | Shared libraries, documentation, test suites | Dead code, orphan configs |
| 🏢 Enterprise | Trained staff, customer relationships, IP | Legacy processes, outdated policy |
| 🏗️ Construction | Cửa sắt, gạch còn tốt, thiết bị điện | Tường nứt, mái hư, nền sụt |

---

### RETIRE × Động: Shutdown Sequence

Trình tự tắt hệ thống an toàn.

```mermaid
sequenceDiagram
    participant DM as Decision Maker
    participant Sys as System (to Retire)
    participant Dep as Dependent Systems
    participant Arc as Archive

    DM->>Dep: Migration notice (deadline)
    Dep->>Dep: Migrate to alternatives
    Dep-->>DM: Migration complete ✅
    
    DM->>Sys: Begin graceful shutdown
    Sys->>Arc: Export data / knowledge
    Sys->>Arc: Salvage reusable components
    Sys->>Sys: Drain: stop accepting new input
    Sys->>Sys: Complete: finish in-progress work
    Sys->>Sys: Shutdown ❌
    Arc-->>DM: Retirement report

    Note over DM,Arc: System lifecycle ends
```

| Miền | Graceful Shutdown Steps |
|------|----------------------|
| 💻 SW | Stop traffic → Drain queue → Export data → Decommission servers → Archive code |
| 🏢 Enterprise | Announce closure → Settle debts → Terminate contracts → Transfer staff → Dissolve legal entity |
| 🏗️ Construction | Clear belongings → Salvage materials → Demolish structure → Dispose waste → Level ground |

---

### RETIRE × Giao diện: Sunset Communication

Thông báo khai tử cho bên ngoài.

```mermaid
sequenceDiagram
    participant DM as Decision Maker
    participant ExtA as User / Customer
    participant ExtB as Partner / Dependent
    participant Alt as Alternative System

    DM->>ExtA: Sunset notice: system retiring on [date]
    DM->>ExtB: Sunset notice: migrate by [date]
    DM->>Alt: Prepare to absorb traffic/load
    
    ExtA->>Alt: Switch to alternative
    ExtB->>Alt: Integrate with alternative
    
    Alt-->>DM: Ready to serve ✅
    DM->>DM: Confirm: all externals migrated
    DM->>DM: Proceed with shutdown

    Note over DM,Alt: Output: Sunset Notice + Migration Complete
```

| Miền | Sunset Notice | Alternative |
|------|--------------|-------------|
| 💻 SW | API deprecation notice (6 months), docs migration guide | New API v2, competitor service |
| 🏢 Enterprise | Customer notice, supplier notice, employee severance | Transferred to acquiring company |
| 🏗️ Construction | Thông báo hàng xóm (tiếng ồn, bụi phá dỡ), xin phép QLXD | Nhà mới / Nhà tạm |

---

## Tổng Kết Ma Trận

| Phase ↓ \ Property → | Tĩnh (Structure) | Động (Behavior) | Giao diện (I/O) |
|----------------------|-------------------|------------------|------------------|
| **① IDEATE** | Stakeholder Mapping | Problem Flow Analysis | Needs Discovery |
| **② DESCRIBE** | Architecture Design | Process Flow Design | Contract Specification |
| **③ BUILD** | Component Assembly | Build Sequence | Integration Testing |
| **④ RUN** | Deployment Topology | Runtime Operations | Monitoring I/O |
| **⑤ EVOLVE** | Diff Analysis | Migration Flow | Changelog Communication |
| **⑥ RETIRE** | Salvage Inventory | Shutdown Sequence | Sunset Communication |

> **Mỗi ô** = 1 loại tư duy/hoạt động cần thực hiện. Khi áp dụng MATA cho miền cụ thể, hãy đi qua tất cả 18 ô để đảm bảo không bỏ sót góc nhìn nào.

---

*Nguồn: MATA Framework v2.0 — bổ sung cho F2-three-properties.md*
*→ Quay lại: [F2-three-properties.md](F2-three-properties.md) · [README.md](../README.md)*
