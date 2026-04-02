# I1 — Instance: Hệ Thống Phần Mềm
### *MATA Framework áp dụng cho Software Systems*

---

## 1. Domain Definition

| Field | Value |
|-------|-------|
| **Tên miền** | Hệ thống Phần mềm (Software System) |
| **Mô tả** | Hệ thống nhân tạo được xây dựng từ mã nguồn, dữ liệu, và hạ tầng kỹ thuật số để tự động hóa xử lý thông tin và cung cấp dịch vụ cho người dùng hoặc hệ thống khác |
| **Boulding Level** | Level 1-3 (Framework → Clockwork → Control System). Hệ thống phức tạp có thể đạt Level 4 (Open System khi tự adaptive) |
| **Stakeholders chính** | Product Owner, Developers, Architects, DevOps, End Users, Business Sponsors |

---

## 2. Ontology — Hệ thống phần mềm gồm những gì?

### 2.1. Subsystems / Components

| # | Tên thành phần | Quan hệ | Mô tả |
|---|---------------|---------|-------|
| 1 | **Presentation Layer** | Composition | UI/UX — giao diện người dùng (Web, Mobile, Desktop, CLI) |
| 2 | **Application/Business Logic** | Composition | Core domain logic — xử lý nghiệp vụ chính |
| 3 | **Data Layer** | Composition | Database, Cache, File Storage — lưu trữ và truy xuất dữ liệu |
| 4 | **Integration Layer** | Composition | API Gateway, Message Queue — kết nối các subsystems và external |
| 5 | **Infrastructure** | Aggregation | Server, Container Runtime, Network — có thể dùng chung (shared infra) |
| 6 | **Observability** | Aggregation | Logging, Monitoring, Tracing — có thể là platform riêng |
| 7 | **Security** | Composition | AuthN, AuthZ, Encryption — cross-cutting concern |
| 8 | **CI/CD Pipeline** | Genesis (⑥) | Hệ thống Creator — sinh ra hệ thống Production |

### 2.2. External Dependencies

| # | Dependency | Quan hệ | Mô tả |
|---|-----------|---------|-------|
| 1 | Cloud Provider (AWS/GCP/Azure) | ⑤ Dependency | Hạ tầng compute/storage/network |
| 2 | Third-party APIs | ⑤ Dependency | Payment, Email, SMS, Maps, AI |
| 3 | Package Registry (npm, PyPI) | ⑤ Dependency | Open-source libraries |
| 4 | DNS / CDN | ⑤ Dependency | Network infrastructure |
| 5 | End Users | ④ Peer Interaction | Người sử dụng hệ thống |
| 6 | Other Internal Systems | ④ Peer Interaction | Microservices ngang hàng |

---

## 3. Epistemology — Biết bằng cách nào?

| Câu hỏi | Phương pháp |
|---------|-------------|
| Thu thập thông tin? | Code review, Architecture Decision Records (ADR), Documentation |
| Đánh giá hoạt động tốt? | Automated Tests (Unit, Integration, E2E), Performance Benchmarks, SLI/SLO |
| Phát hiện vấn đề? | Monitoring (Prometheus, Grafana), Alerting (PagerDuty), Error Tracking (Sentry), APM |
| Hiểu user behavior? | Analytics (Mixpanel, Amplitude), A/B Testing, User Research |

---

## 4. Axiology — Cái gì quan trọng nhất?

| Rank | Giá trị | Giải thích |
|------|---------|------------|
| 1 | **Correctness** (Đúng đắn) | Hệ thống phải làm đúng chức năng yêu cầu |
| 2 | **Reliability** (Tin cậy) | Uptime, Error rate, Data integrity |
| 3 | **Security** (Bảo mật) | Bảo vệ dữ liệu, chống tấn công |
| 4 | **Performance** (Hiệu năng) | Response time, Throughput |
| 5 | **Maintainability** (Bảo trì) | Code chất lượng, dễ đọc, dễ sửa |
| 6 | **Scalability** (Mở rộng) | Tăng tải mà không redesign |

---

## 5. Áp Dụng 3 Tính Chất (Trụ 2)

### 5.1. Tĩnh — Cấu trúc (C4 Zoom Levels)

| C4 Level | Software System |
|----------|----------------|
| **L1 Context** | System + Users + External APIs + Other Internal Systems |
| **L2 Container** | Web App, Mobile App, API Server, Database, Message Queue, Cache |
| **L3 Component** | Controllers, Services, Repositories, Domain Models, Middleware |
| **L4 Code** | Classes, Functions, Interfaces, Data Structures |

**Diagram mẫu — L2 Container:**
```mermaid
graph TB
    User["👤 User"] --> WebApp["Web App<br/>(React)"]
    User --> MobileApp["Mobile App<br/>(Flutter)"]
    WebApp --> API["API Server<br/>(Node.js)"]
    MobileApp --> API
    API --> DB["Database<br/>(PostgreSQL)"]
    API --> Cache["Cache<br/>(Redis)"]
    API --> MQ["Message Queue<br/>(RabbitMQ)"]
    MQ --> Worker["Background Worker<br/>(Python)"]
    Worker --> DB
    API --> ExtPay["💳 Payment API<br/>(Stripe)"]
    API --> ExtEmail["📧 Email API<br/>(SendGrid)"]
```

### 5.2. Động — Hành vi

Các luồng tương tác chính:

| # | Luồng | Trigger | Components involved | Kết quả |
|---|-------|---------|-------------------|---------|
| 1 | User Registration | User submit form | WebApp → API → DB → EmailAPI | Account created, welcome email |
| 2 | Order Processing | User places order | WebApp → API → PaymentAPI → DB → MQ → Worker | Order confirmed, payment processed |
| 3 | Background Job | Scheduled/Event | MQ → Worker → DB → API | Data processed, notifications sent |

**Sequence Diagram mẫu — Order Processing:**
```mermaid
sequenceDiagram
    participant U as User
    participant W as Web App
    participant A as API Server
    participant P as Payment API
    participant D as Database
    participant Q as Message Queue
    participant Wk as Worker

    U->>W: Place order
    W->>A: POST /orders
    A->>D: Save order (status: pending)
    A->>P: Charge payment
    P-->>A: Payment confirmed
    A->>D: Update order (status: paid)
    A->>Q: Emit "order.paid" event
    A-->>W: 200 OK {order_id}
    W-->>U: Order confirmation page
    Q->>Wk: Process "order.paid"
    Wk->>D: Update inventory
    Wk->>D: Create shipping label
```

### 5.3. Giao diện ngoài — SIPOC

| SIPOC | Software System |
|-------|----------------|
| **Supplier** | Users (input data), External APIs (payment, email), Database (stored data) |
| **Input** | HTTP Requests, Events, Scheduled triggers, User data |
| **Process** | Business logic: validate → process → transform → persist → notify |
| **Output** | HTTP Responses, Processed data, Events, Notifications, Reports |
| **Customer** | End Users, Admin Users, Downstream Services, BI/Analytics |

---

## 6. Áp Dụng 6 Giai Đoạn (Trụ 3)

| # | Giai đoạn | Artifacts phần mềm | Tools |
|---|-----------|-------------------|-------|
| ① | **IDEATE** | PRD, User Stories, Problem Statement, RFC | Jira, Notion, Google Docs |
| ② | **DESCRIBE** | System Design Doc, C4 Diagrams, API Spec (OpenAPI), DB Schema, ADR | Mermaid, Structurizr, Swagger |
| ③ | **BUILD** | Source Code, Unit Tests, Integration Tests, Docker Image, Helm Chart | IDE, Git, Docker, CI pipeline |
| ④ | **RUN** | Deployment Config, Runbook, Monitoring Dashboard, Alerting Rules, Incident Playbook | K8s, Terraform, Grafana, PagerDuty |
| ⑤ | **EVOLVE** | Refactoring Plan, Tech Debt Tracker, Migration Guide, Changelog, Major Version Plan | SonarQube, ADR, Semver |
| ⑥ | **RETIRE** | EOL Announcement, Data Migration Script, API Sunset Plan, Decommission Checklist | Custom scripts, Communication plan |

### Build Pipeline — Sequence Diagram
```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Git as Git Repository
    participant CI as CI Pipeline
    participant Test as Test Suite
    participant Reg as Container Registry
    participant CD as CD Pipeline
    participant Prod as Production

    Dev->>Git: Push code
    Git->>CI: Trigger build
    CI->>CI: Compile / Lint
    CI->>Test: Run tests
    Test-->>CI: Pass ✅
    CI->>Reg: Push Docker image
    CI->>CD: Trigger deployment
    CD->>Prod: Deploy (rolling update)
    Prod-->>CD: Health check ✅
    
    Note over Dev,Prod: Genesis relation: CI/CD (Creator) → Production App (Product)
```

---

## 7. Cross-Domain Insights (Trụ 4)

Patterns từ miền khác áp dụng cho phần mềm:

| Pattern | Từ miền | Cách áp dụng | Kết quả |
|---------|---------|-------------|---------|
| **Assembly Line** | Manufacturing (Ford, Toyota) | CI/CD Pipeline = Dây chuyền lắp ráp tự động | Consistent, repeatable builds |
| **Lean / Kanban** | Manufacturing (Toyota) | Kanban board cho task management, WIP limits | Reduce waste, improve flow |
| **Triage** | Medicine (Emergency Room) | Bug triage: Critical → High → Medium → Low | Prioritized incident response |
| **Blueprint** | Construction (Architecture) | System Design Doc = Blueprint trước khi code | Reduce rework, align team |
| **Building Code** | Construction (Regulation) | Coding Standards, Linting Rules = Building Code | Consistent quality baseline |
| **Quality Inspection** | Manufacturing | Code Review = Quality Inspection at each stage | Defect prevention |
| **Org Chart** | Enterprise | Team Topologies = Architectural boundaries (Conway) | Aligned ownership |

---

## 8. VSM Mapping — 5 Subsystems của Software Organization

| VSM System | Chức năng | Hiện thực trong Software Org |
|-----------|----------|-------------------------------|
| **S1 — Operations** | Produce value | Feature Teams / Stream-aligned Teams |
| **S2 — Coordination** | Prevent conflict | API Standards, Shared Libraries, Service Mesh |
| **S3 — Control** | Monitor present | Engineering Manager, Sprint Reviews, SLI/SLO Dashboards |
| **S4 — Intelligence** | Scan future | Tech Radar, R&D Spikes, Architecture Reviews, Market Analysis |
| **S5 — Policy** | Maintain identity | CTO / VP Engineering, Engineering Principles, ADRs |

---

*Instance v1.0 | MATA Framework*
*→ Quay lại: [README.md](../README.md) · [Template](I0-instance-template.md)*
