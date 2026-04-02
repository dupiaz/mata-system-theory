# F2 — 3 Tính Chất Của Một Hệ Thống
### *Trụ 2: Ba góc nhìn để mô tả bất kỳ hệ thống nào*

---

## Tổng Quan

Bất kỳ hệ thống nào cũng có thể được mô tả qua **3 góc nhìn** (viewpoints):

```
┌───────────────────────────────────────────────────┐
│              HỆ THỐNG X                           │
├────────────────┬────────────────┬─────────────────┤
│   TĨNH         │   ĐỘNG          │   GIAO DIỆN    │
│   (Structure)  │   (Behavior)   │   (Interface)   │
│                │                │                 │
│   Các thành    │   Các thành    │   Hệ thống      │
│   phần là gì?  │   phần tương   │   nhận gì /     │
│   Kết nối      │   tác nhau     │   trả ra gì     │
│   ra sao?      │   thế nào      │   cho bên       │
│                │   theo thời    │   ngoài?         │
│                │   gian?        │                 │
└────────────────┴────────────────┴─────────────────┘
```

---

## Tính Chất 1: TĨNH — Cấu Trúc (Static Structure)

> **"Các thành phần là gì và chúng kết nối với nhau như thế nào?"**

### Câu hỏi chính
- Hệ thống gồm những thành phần nào?
- Các thành phần kết nối với nhau ra sao?
- Cấu trúc phân cấp thế nào?
- Ranh giới hệ thống ở đâu?

### Diagram tương đương theo miền

| Miền | Diagram mô tả Tĩnh |
|------|---------------------|
| Phần mềm | Class Diagram, Component Diagram, C4 Model, Package Diagram |
| Doanh nghiệp | Org Chart, Capability Map, Value Stream Map |
| Xây dựng | Bản vẽ kết cấu, sơ đồ mặt bằng, bản vẽ hệ thống kỹ thuật |
| Tổng quát | Block Definition Diagram (SysML) |

### C4 Model Integration — 4 mức zoom cho Tĩnh

C4 Model (Simon Brown) cung cấp **implementation pattern** cho Tính Tĩnh với 4 mức trừu tượng:

```
Zoom Level 1: CONTEXT  ──── Hệ thống + môi trường bên ngoài
Zoom Level 2: CONTAINER ──── Các "hộp" lớn bên trong hệ thống
Zoom Level 3: COMPONENT ──── Các thành phần chi tiết bên trong mỗi hộp
Zoom Level 4: CODE       ──── Chi tiết implementation (tùy chọn)
```

#### C4 áp dụng cho mọi miền

| C4 Level | Phần mềm | Doanh nghiệp | Xây dựng |
|----------|---------|---------------|----------|
| **L1 Context** | System + users, external APIs | Tổ chức + KH, đối tác, cơ quan | Công trình + hạ tầng xung quanh |
| **L2 Container** | Web app, DB, API, Message Queue | Division, Department, BU | Tầng, Khối nhà, Khu vực |
| **L3 Component** | Controllers, Services, Repos | Nhóm chức năng, vai trò | Phòng, Hệ thống KT (điện, nước) |
| **L4 Code** | Class, Function, Method | SOP, Checklist, JD | Chi tiết thi công, spec vật liệu |

### Sequence Diagram mẫu — Mô tả tĩnh
```mermaid
graph TB
    subgraph System["Hệ thống X (C4-L2: Container level)"]
        A["Container A<br/>Web App"] --- B["Container B<br/>API Server"]
        B --- C["Container C<br/>Database"]
        B --- D["Container D<br/>Message Queue"]
    end
    U["User"] --> A
    E["External System"] --> B
```

---

## Tính Chất 2: ĐỘNG — Hành Vi (Dynamic Behavior)

> **"Các thành phần bên trong tương tác với nhau như thế nào theo thời gian?"**

### Câu hỏi chính
- Khi nhận một yêu cầu, luồng xử lý đi qua những thành phần nào?
- Thứ tự tương tác ra sao?
- Có vòng lặp feedback nào?
- Trạng thái thay đổi thế nào theo thời gian?

### Diagram tương đương theo miền

| Miền | Diagram mô tả Động |
|------|---------------------|
| Phần mềm | Sequence Diagram, State Machine, Activity Diagram |
| Doanh nghiệp | Business Process Flow (BPMN), Workflow Diagram |
| Xây dựng | Quy trình thi công, Gantt Chart |
| Tổng quát | Internal Block Diagram (SysML), State Machine Diagram |

### Sequence Diagram mẫu — Hành vi nội bộ
```mermaid
sequenceDiagram
    participant A as Component A
    participant B as Component B
    participant C as Component C
    participant D as Component D

    Note over A,D: Luồng xử lý bên trong hệ thống
    A->>B: 1. Gửi yêu cầu
    B->>C: 2. Truy vấn dữ liệu
    C-->>B: 3. Trả kết quả
    B->>D: 4. Gửi sự kiện
    D-->>B: 5. Xác nhận
    B-->>A: 6. Trả phản hồi
```

### Feedback Loops

Tính Động bao gồm cả **vòng lặp phản hồi** (feedback loops):

```mermaid
graph LR
    A["Input"] --> B["Process"]
    B --> C["Output"]
    C --> D["Sensor / Monitor"]
    D -->|"Feedback Signal"| B
```

| Miền | Feedback Loop |
|------|---------------|
| Phần mềm | Monitoring → Auto-scaling → Performance adjustment |
| Doanh nghiệp | KPI Review → Process Adjustment → Improved Results |
| Xây dựng | Inspection → Fix Defects → Re-inspect |

---

## Tính Chất 3: GIAO DIỆN — Input/Output với Bên Ngoài (External Interface)

> **"Hệ thống nhận vào gì và trả ra gì cho thế giới bên ngoài?"**

### Câu hỏi chính
- Ai/cái gì tương tác với hệ thống từ bên ngoài?
- Hệ thống nhận input gì?
- Hệ thống trả output gì?
- Contract/protocol giữa hệ thống và bên ngoài là gì?

### Diagram tương đương theo miền

| Miền | Diagram mô tả Giao diện |
|------|--------------------------|
| Phần mềm | API Contract (OpenAPI), Context Diagram (C4-L1), Interface Specification |
| Doanh nghiệp | SIPOC (Supplier-Input-Process-Output-Customer), SLA contracts |
| Xây dựng | Bản vẽ phối cảnh, kết nối hạ tầng bên ngoài (điện/nước/đường) |
| Tổng quát | Use Case Diagram (UML) |

### Sequence Diagram mẫu — Giao diện bên ngoài
```mermaid
sequenceDiagram
    participant Ext1 as External Actor 1<br/>(Customer/User)
    participant Sys as System X
    participant Ext2 as External System 2<br/>(Partner/API)

    Ext1->>Sys: Input / Request
    Sys->>Ext2: Delegate / Query
    Ext2-->>Sys: External Response
    Sys-->>Ext1: Output / Response
    
    Note over Ext1,Ext2: Hệ thống nhận Input, xử lý, trả Output
```

### SIPOC — Công cụ mô tả Interface phổ quát

SIPOC map hoàn hảo vào Tính chất 3:

```
Supplier → Input → [PROCESS (Hệ thống)] → Output → Customer
```

| Element | Phần mềm | Doanh nghiệp | Xây dựng |
|---------|---------|---------------|----------|
| Supplier | Upstream API, User | Nhà cung cấp | Nhà cung cấp vật liệu |
| Input | HTTP Request, Data | Nguyên liệu, Đơn hàng | Vật liệu, bản vẽ |
| Process | Business Logic | Quy trình sản xuất | Quy trình thi công |
| Output | HTTP Response, Events | Sản phẩm, Báo cáo | Công trình hoàn thiện |
| Customer | Downstream API, User | Khách hàng | Chủ nhà |

---

## So Sánh Với Các Framework Khác

### Kruchten 4+1 View Model (1995)

| Kruchten View | MATA Tính chất | Nhận xét |
|---------------|---------------|----------|
| Logical View | Tĩnh (Structure) | ✅ Tương đương |
| Process View | Động (Behavior) | ✅ Tương đương |
| Development View | — | ❌ MATA không có riêng (gộp vào Tĩnh) |
| Physical View | — | ❌ MATA không có riêng (gộp vào Tĩnh khi deploy) |
| Scenarios (+1) | Giao diện ngoài (I/O) | ≈ Gần tương đương |

### INCOSE Structure-Behavior-Interface

| INCOSE | MATA Tính chất | Nhận xét |
|--------|---------------|----------|
| Structure | Tĩnh | ✅ Hoàn toàn giống |
| Behavior | Động | ✅ Hoàn toàn giống |
| Interface | Giao diện ngoài | ✅ Hoàn toàn giống |

> **Kết luận**: 3 tính chất MATA **khớp hoàn toàn** với INCOSE "Structure-Behavior-Interface" — framework được chuẩn hóa bởi hội Systems Engineering quốc tế. Đây là xác nhận rằng 3 tính chất này là **phổ quát**.

---

## Ma Trận 3D: Tính Chất × Giai Đoạn × Loại Hệ Thống

Mỗi "ô" trong ma trận = một loại diagram/tài liệu cần tạo:

| Giai đoạn ↓ \ Tính chất → | Tĩnh (Structure) | Động (Behavior) | Giao diện (I/O) |
|---------------------------|-------------------|-----------------|------------------|
| **1. IDEATE** | Stakeholder Map | Problem Flow | Needs/Wants |
| **2. DESCRIBE** | Architecture Diagram | Process Flow | API/Contract Spec |
| **3. BUILD** | Component Assembly | Build Sequence | Integration Test |
| **4. RUN** | Deployment Diagram | Runtime Flow | Monitoring Dashboard |
| **5. EVOLVE** | Diff: Old vs New | Migration Flow | Changelog |
| **6. RETIRE** | Salvage Inventory | Shutdown Sequence | Sunset Notice |

> 📎 **Sequence Diagrams chi tiết cho mỗi ô**: Xem [F2A-3d-matrix-diagrams.md](F2A-3d-matrix-diagrams.md) — 18 diagrams đầy đủ với ví dụ cross-domain.

---

*Nguồn: INCOSE SE Handbook, Kruchten (1995), Simon Brown C4 Model, SysML*
*→ Quay lại: [README.md](../README.md)*
