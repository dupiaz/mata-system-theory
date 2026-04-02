# I2 — Instance: Hệ Thống Doanh Nghiệp
### *MATA Framework áp dụng cho Enterprise Systems*

---

## 1. Domain Definition

| Field | Value |
|-------|-------|
| **Tên miền** | Hệ thống Doanh nghiệp (Enterprise System) |
| **Mô tả** | Hệ thống tổ chức gồm con người, quy trình, công nghệ và tài sản phối hợp để tạo ra giá trị kinh tế cho khách hàng và stakeholders |
| **Boulding Level** | Level 8 (Social Organization) — cao hơn phần mềm, chứa yếu tố con người, văn hóa, chính trị |
| **Stakeholders chính** | Founder/CEO, Board of Directors, Managers, Employees, Customers, Investors, Regulators |

---

## 2. Ontology — Doanh nghiệp gồm những gì?

### 2.1. Subsystems / Components

| # | Tên thành phần | Quan hệ | Mô tả |
|---|---------------|---------|-------|
| 1 | **Strategy & Governance** | Composition | Hội đồng quản trị, Ban lãnh đạo — thiết lập vision, policy |
| 2 | **Core Operations** | Composition | Hoạt động kinh doanh chính tạo ra doanh thu (sản xuất, dịch vụ, bán hàng) |
| 3 | **Sales & Marketing** | Composition | Tiếp cận khách hàng, bán hàng, xây dựng thương hiệu |
| 4 | **Product / R&D** | Composition | Nghiên cứu, phát triển sản phẩm/dịch vụ mới |
| 5 | **Finance & Accounting** | Composition | Quản lý tài chính, kế toán, dòng tiền |
| 6 | **Human Resources** | Composition | Tuyển dụng, đào tạo, chính sách nhân sự |
| 7 | **IT / Technology** | Aggregation | Hạ tầng công nghệ — có thể outsource, dùng chung |
| 8 | **Legal & Compliance** | Composition | Tuân thủ pháp luật, quản lý rủi ro pháp lý |
| 9 | **Supply Chain / Procurement** | Aggregation | Chuỗi cung ứng — gồm đối tác bên ngoài |

### 2.2. External Dependencies

| # | Dependency | Quan hệ | Mô tả |
|---|-----------|---------|-------|
| 1 | Khách hàng (Customers) | ④ Peer Interaction | Nguồn doanh thu — tương tác 2 chiều |
| 2 | Nhà cung cấp (Suppliers) | ⑤ Dependency | Cung cấp nguyên vật liệu, dịch vụ |
| 3 | Ngân hàng / Nhà đầu tư | ⑤ Dependency | Nguồn vốn |
| 4 | Cơ quan quản lý (Regulators) | ⑤ Dependency | Quy định pháp luật phải tuân thủ |
| 5 | Đối thủ cạnh tranh | ④ Peer Interaction | Cùng tồn tại trong thị trường (Context C = thị trường) |
| 6 | Đối tác chiến lược | ④ Peer Interaction | Hợp tác cùng phát triển |

---

## 3. Epistemology — Biết bằng cách nào?

| Câu hỏi | Phương pháp |
|---------|-------------|
| Thu thập thông tin? | Nghiên cứu thị trường, Survey khách hàng, Phỏng vấn nhân viên, Audit nội bộ |
| Đánh giá hoạt động tốt? | KPIs (Revenue, Profit, NPS, Employee Satisfaction), OKRs, BSC (Balanced Scorecard) |
| Phát hiện vấn đề? | Monthly reviews, Quarterly business reviews, Financial reports, Customer complaints |
| Hiểu thị trường? | SWOT, PESTEL, Porter's Five Forces, Market Research |

---

## 4. Axiology — Cái gì quan trọng nhất?

| Rank | Giá trị | Giải thích |
|------|---------|------------|
| 1 | **Viability** (Tồn tại được) | Doanh nghiệp phải sống sót — dòng tiền dương |
| 2 | **Customer Value** (Giá trị cho KH) | Lý do tồn tại — giải quyết vấn đề của khách hàng |
| 3 | **Compliance** (Tuân thủ) | Hoạt động đúng pháp luật |
| 4 | **Growth** (Tăng trưởng) | Mở rộng thị phần, doanh thu |
| 5 | **Efficiency** (Hiệu quả) | Tối ưu chi phí, quy trình |
| 6 | **Innovation** (Đổi mới) | Tạo sản phẩm/dịch vụ mới |

---

## 5. Áp Dụng 3 Tính Chất (Trụ 2)

### 5.1. Tĩnh — Cấu trúc (C4 Zoom Levels)

| C4 Level | Enterprise System |
|----------|------------------|
| **L1 Context** | Doanh nghiệp + Khách hàng + Nhà cung cấp + Đối thủ + Cơ quan quản lý |
| **L2 Container** | Divisions / Business Units (Sales, Operations, Finance, HR, IT, R&D) |
| **L3 Component** | Teams, Functional Groups, Roles within each BU |
| **L4 Code** | SOPs, Checklists, Job Descriptions, Policy documents |

**Diagram mẫu — L2 Container (Org Structure):**
```mermaid
graph TB
    BOD["🏛️ Board of Directors<br/>(S5 - Policy)"] --> CEO["👔 CEO"]
    CEO --> CTO["CTO<br/>IT & Technology"]
    CEO --> CFO["CFO<br/>Finance"]
    CEO --> COO["COO<br/>Operations"]
    CEO --> CMO["CMO<br/>Marketing & Sales"]
    CEO --> CHRO["CHRO<br/>Human Resources"]
    
    COO --> OPS["Core Operations<br/>(S1 - Operations)"]
    CMO --> SALES["Sales Team"]
    CMO --> MKT["Marketing Team"]
    CTO --> DEV["Development"]
    CTO --> INFRA["Infrastructure"]
    CFO --> ACC["Accounting"]
    CFO --> FP["Financial Planning"]
    
    EXT_CUST["👤 Customers"] -.-> SALES
    EXT_SUP["📦 Suppliers"] -.-> OPS
    EXT_REG["⚖️ Regulators"] -.-> CFO
```

### 5.2. Động — Hành vi

Các luồng tương tác chính:

| # | Luồng | Trigger | Components involved |
|---|-------|---------|-------------------|
| 1 | **Order-to-Cash** | Customer places order | Sales → Operations → Finance → Logistics → Customer |
| 2 | **Hire-to-Retire** | Hiring need | Manager → HR → Candidate → HR → Employee → Exit |
| 3 | **Procure-to-Pay** | Need raw materials | Operations → Procurement → Supplier → Finance |
| 4 | **Issue-to-Resolution** | Customer complaint | Customer → Support → Operations → Customer |
| 5 | **Plan-to-Execute** | Strategic goal | Board → CEO → Managers → Teams → Review |

**Sequence Diagram mẫu — Order-to-Cash:**
```mermaid
sequenceDiagram
    participant C as Customer
    participant S as Sales
    participant O as Operations
    participant SC as Supply Chain
    participant F as Finance
    participant L as Logistics

    C->>S: Place order
    S->>S: Validate order + check credit
    S->>O: Create work order
    O->>SC: Request materials
    SC-->>O: Materials delivered
    O->>O: Produce / Fulfill
    O->>L: Ship to customer
    L->>C: Deliver product
    C->>F: Payment
    F->>F: Record revenue
    F-->>S: Commission calculated
    
    Note over C,F: End-to-end value stream
```

### 5.3. Giao diện ngoài — SIPOC

| SIPOC | Enterprise System |
|-------|------------------|
| **Supplier** | Nhà cung cấp vật liệu, Vendors dịch vụ, Freelancers, Nhà đầu tư (vốn) |
| **Input** | Đơn hàng, Nguyên vật liệu, Vốn, Nhân lực, Thông tin thị trường |
| **Process** | Value Chain: R&D → Procurement → Production → Marketing → Sales → Delivery → Support |
| **Output** | Sản phẩm/Dịch vụ, Doanh thu, Báo cáo tài chính, Việc làm, Thuế |
| **Customer** | Khách hàng cuối, Đối tác, Nhà đầu tư, Xã hội |

---

## 6. Áp Dụng 6 Giai Đoạn (Trụ 3)

| # | Giai đoạn | Artifacts doanh nghiệp | Tools / Methods |
|---|-----------|----------------------|----------------|
| ① | **IDEATE** | Business Plan, Market Analysis, SWOT, Feasibility Study, Vision Statement | Lean Canvas, BMC |
| ② | **DESCRIBE** | Org Design, Process Design, SIPOC, JDs, Budget Plan, RACI Matrix | BPMN, Visio, Miro |
| ③ | **BUILD** | Đăng ký kinh doanh, Tuyển dụng, Setup văn phòng, Mua thiết bị, Pilot program | HR tools, ERP setup |
| ④ | **RUN** | Daily operations, KPI Dashboard, Monthly/Quarterly Reviews, Customer Service | ERP, CRM, BI tools |
| ⑤ | **EVOLVE** | Tái cơ cấu, Digital Transformation, M&A, New market entry, Process optimization | Change Management |
| ⑥ | **RETIRE** | Giải thể, Thanh lý tài sản, Bàn giao nghĩa vụ, Đóng pháp nhân | Legal, Accounting |

### Startup Lifecycle — Sequence Diagram
```mermaid
sequenceDiagram
    participant F as Founder
    participant M as Market
    participant I as Investor
    participant T as Team
    participant C as Customer

    Note over F,C: ① IDEATE
    F->>M: Research market opportunity
    M-->>F: Pain point identified
    F->>F: Write business plan
    
    Note over F,C: ② DESCRIBE
    F->>F: Design org structure
    F->>F: Define processes (SIPOC)
    F->>I: Pitch deck
    I-->>F: Funding ✅
    
    Note over F,C: ③ BUILD
    F->>T: Recruit core team
    T->>T: Setup operations
    T->>C: Pilot / Beta test
    C-->>T: Feedback
    
    Note over F,C: ④ RUN
    T->>C: Launch product/service
    C->>T: Revenue
    T->>T: Monitor KPIs
    
    Note over F,C: ⑤ EVOLVE
    T->>T: Review + Optimize
    T->>M: Expand to new segments
```

---

## 7. Cross-Domain Insights (Trụ 4)

Patterns từ phần mềm áp dụng cho doanh nghiệp:

| Pattern SW | Khái niệm Enterprise | Cách áp dụng | Lợi ích |
|-----------|----------------------|-------------|---------|
| **Microservices** | Autonomous Teams | Mỗi team sở hữu end-to-end 1 product/service, có P&L riêng | Tốc độ ra quyết định, ownership |
| **API Contract** | SLA giữa phòng ban | Phòng ban A cam kết deliverable X cho phòng B, với timeline Y | Giảm conflict, rõ ràng trách nhiệm |
| **CI/CD Pipeline** | Quy trình tuyển dụng chuẩn | Mỗi bước (screening→interview→offer) tự động, có gate review | Consistent quality of hire |
| **Git Version Control** | Policy versioning | Mỗi thay đổi policy có author, timestamp, diff, rollback | Audit trail, accountability |
| **Monitoring + Alerting** | KPI Dashboard + Escalation | Real-time dashboard, auto-alert khi KPI vượt ngưỡng | Early problem detection |
| **Dependency Injection** | Outsourcing Strategy | Depend on contract (interface), swap vendor dễ dàng | Flexibility, reduced vendor lock-in |
| **Circuit Breaker** | Escalation Policy | Khi quy trình cấp dưới fail liên tục → tự động escalate lên cấp cao hơn | Prevent cascading failures |
| **Refactoring** | Tái cơ cấu | Thay đổi cấu trúc nội bộ mà không thay đổi output cho khách hàng | Improve efficiency without disruption |
| **Unit Testing** | Process Audit | Kiểm tra từng bước quy trình riêng lẻ trước khi kiểm tra tổng thể | Defect localization |
| **Feature Flag** | Pilot Program | Triển khai tính năng mới cho 1 nhóm nhỏ trước khi roll-out toàn bộ | Risk reduction |

---

## 8. VSM Mapping — 5 Subsystems của Enterprise

| VSM System | Chức năng | Hiện thực trong Enterprise |
|-----------|----------|---------------------------|
| **S1 — Operations** | Produce value | Business Units, Departments tạo ra sản phẩm/dịch vụ |
| **S2 — Coordination** | Prevent conflict | HR, Internal Communications, Shared Services, Project Mgmt Office |
| **S3 — Control** | Monitor present | Middle Management, KPI Reviews, Monthly Reports, Internal Audit |
| **S4 — Intelligence** | Scan future | R&D, Market Research, Strategic Planning, Business Development |
| **S5 — Policy** | Maintain identity | Board of Directors, CEO, Company Vision & Values, Governance |

### VSM Diagram
```mermaid
graph TB
    subgraph Enterprise["Doanh Nghiệp (Viable System)"]
        S5["S5 — Policy<br/>Board / CEO<br/>Vision & Values"]
        S4["S4 — Intelligence<br/>R&D / Strategy<br/>Future scanning"]
        S3["S3 — Control<br/>Management<br/>KPI & Performance"]
        S2["S2 — Coordination<br/>HR / PMO / Shared Services<br/>Prevent conflicts"]
        
        subgraph S1["S1 — Operations"]
            BU1["BU 1<br/>Product A"]
            BU2["BU 2<br/>Product B"]
            BU3["BU 3<br/>Service C"]
        end
    end
    
    ENV["🌍 Environment<br/>(Market, Competitors, Regulators)"]
    
    S5 --> S4
    S5 --> S3
    S4 -.->|"Strategy"| S3
    S3 --> S2
    S3 --> S1
    S2 --> BU1
    S2 --> BU2
    S2 --> BU3
    S4 -.->|"Scan"| ENV
    S1 -.->|"Output"| ENV
    ENV -.->|"Feedback"| S4
```

### Tính Đệ Quy (Recursion)

Mỗi S1 (Business Unit) tự nó cũng là một viable system:

```
Enterprise (S1-S5)
├── BU 1 (S1-S5 bên trong)
│   ├── Team A (S1-S5 bên trong)
│   │   ├── Individual (S1-S5 bên trong — self-management)
│   ...
├── BU 2 (S1-S5 bên trong)
...
```

> **Đây chính là isomorphism fractal**: cùng cấu trúc 5 hệ thống con lặp lại ở mọi cấp độ tổ chức. Pattern KHÔNG thay đổi — chỉ scale thay đổi.

---

## 9. So Sánh Song Song: Enterprise vs Software

| Khía cạnh | 🏢 Enterprise | 💻 Software |
|-----------|--------------|------------|
| **Component** | Phòng ban, Team | Service, Module |
| **Interface** | SLA, MOU, Contract | API Contract |
| **Boundary** | Pháp nhân, P&L ownership | Bounded Context |
| **Deploy** | Khai trương, GoLive | Deploy to production |
| **Monitor** | KPI Dashboard | Grafana/Prometheus |
| **Rollback** | Thu hồi quyết định | Git revert |
| **Refactor** | Tái cơ cấu | Code refactoring |
| **Retire** | Giải thể công ty | EOL / Deprecate |
| **Version** | Policy v2, Process v3 | API v2, App v3 |
| **Testing** | Pilot, Trial, Audit | Unit/Integration/E2E test |
| **Dependency** | Nhà cung cấp | npm package, External API |
| **Creator → Product** | Founder → Company | CI/CD → Application |

---

*Instance v1.0 | MATA Framework*
*→ Quay lại: [README.md](../README.md) · [Template](I0-instance-template.md) · [So sánh Software](I1-software-system.md)*
