# F1 — 7 Quan Hệ Giữa Các Hệ Thống
### *Trụ 1: Taxonomy đầy đủ các loại liên kết hệ thống*

---

## Tổng Quan

Mọi hệ thống đều tồn tại trong **mạng lưới quan hệ** với các hệ thống khác. MATA định nghĩa **7 loại quan hệ cơ bản**, phân thành 4 nhóm:

```
┌─────────────────────────────────────────────────────────────────┐
│                 7 QUAN HỆ GIỮA CÁC HỆ THỐNG                   │
├────────────┬────────────────────────────────────────────────────┤
│ Nhóm       │ Quan hệ                                           │
├────────────┼────────────────────────────────────────────────────┤
│ CẤU TRÚC   │ ① Composition  ·  ② Aggregation                   │
│ (has-a)    │    [A chứa B]      [A gom B, B có thể tách]       │
├────────────┼────────────────────────────────────────────────────┤
│ PHÂN LOẠI  │ ③ Generalization                                   │
│ (is-a)     │    [B là loại/phiên bản tiến hóa của A]            │
├────────────┼────────────────────────────────────────────────────┤
│ KẾT NỐI    │ ④ Peer Interaction  ·  ⑤ Dependency                │
│ (links)    │    [A ↔ B ngang hàng]   [A → phụ thuộc B]         │
├────────────┼────────────────────────────────────────────────────┤
│ SÁNG TẠO   │ ⑥ Genesis  ·  ⑦ Realization                       │
│ (creates)  │    [A sinh B khác loại]   [A hiện thực hóa spec I] │
└────────────┴────────────────────────────────────────────────────┘
```

---

## ① COMPOSITION — Chứa Chặt

> **"A chứa B. B không thể tồn tại ngoài A. Lifecycle gắn chặt."**

### Ký hiệu
```
A ◆────── B    (A contains B, B dies with A)
```

### Ví dụ cross-domain

| Miền | System A (Container) | System B (Part) | B chết khi A chết? |
|------|---------------------|-----------------|---------------------|
| Phần mềm | Monolith Application | Internal Module | ✅ Có |
| Phần mềm | Class | Private Method | ✅ Có |
| Doanh nghiệp | Phòng ban | Vai trò nhân viên (trong phòng) | ✅ Vai trò mất khi phòng giải thể |
| Xây dựng | Ngôi nhà | Phòng ngủ | ✅ Phòng không tồn tại ngoài nhà |

### Tính chất
- **Lifecycle coupling**: B sinh và chết cùng A
- **Identity**: B chỉ có ý nghĩa trong ngữ cảnh A
- **Exclusive ownership**: B chỉ thuộc 1 A duy nhất
- **Emergent behavior**: A có tính chất mà B đơn lẻ không có

### Sequence Diagram mẫu
```mermaid
sequenceDiagram
    participant Creator as Creator System
    participant A as System A
    participant B as Component B (inside A)

    Creator->>A: create()
    activate A
    A->>B: create()
    activate B
    Note over A,B: B lives inside A
    
    Creator->>A: destroy()
    A->>B: destroy()
    deactivate B
    deactivate A
    Note over B: B destroyed with A
```

---

## ② AGGREGATION — Gom Nhóm Lỏng

> **"A gom B vào. B có thể tồn tại độc lập ngoài A."**

### Ký hiệu
```
A ◇────── B    (A aggregates B, B can survive without A)
```

### Ví dụ cross-domain

| Miền | System A (Aggregator) | System B (Member) | B sống khi A chết? |
|------|----------------------|-------------------|---------------------|
| Phần mềm | Docker Compose Stack | PostgreSQL Container | ✅ Chạy riêng được |
| Phần mềm | npm Package | Lodash dependency | ✅ Lodash tồn tại độc lập |
| Doanh nghiệp | Tập đoàn | Công ty thành viên | ✅ Có thể tách ra |
| Doanh nghiệp | Dự án | Nhân viên tham gia | ✅ Nhân viên vẫn tồn tại |
| Xây dựng | Khu đô thị | Ngôi nhà đơn lẻ | ✅ Nhà vẫn là nhà |

### Tính chất
- **Lifecycle independence**: B có lifecycle riêng
- **Shared ownership**: B có thể thuộc nhiều A cùng lúc
- **Weaker coupling**: Thay B bằng B' dễ hơn trong Composition
- **Reusability**: B có thể tái sử dụng trong nhiều ngữ cảnh

### So sánh Composition vs Aggregation

| Aspect | Composition (◆) | Aggregation (◇) |
|--------|-----------------|-----------------|
| B chết khi A chết? | ✅ Có | ❌ Không |
| B thuộc bao nhiêu A? | 1 duy nhất | Nhiều A |
| Coupling strength | Chặt (tight) | Lỏng (loose) |
| Thay thế B | Khó | Dễ |
| Ví dụ SW | Class → Private Field | Service → Database |
| Ví dụ BIZ | Phòng ban → Vai trò | Dự án → Nhân viên |

---

## ③ GENERALIZATION — Kế Thừa / Tiến Hóa

> **"B là một loại (is-a) của A. B kế thừa mọi tính chất A và bổ sung thêm."**

### Ký hiệu
```
B ──extends──▷ A    (B is-a specialized version of A)
```

### Ví dụ cross-domain

| Miền | System A (General) | System B (Specialized) | Bổ sung gì? |
|------|-------------------|----------------------|-------------|
| Phần mềm | `Vehicle` class | `ElectricCar` class | + Battery, Charging |
| Phần mềm | REST API v1 | REST API v2 | + New endpoints, deprecations |
| Doanh nghiệp | Mô hình "Bán lẻ" | "Bán lẻ Online" | + Logistics, E-commerce platform |
| Doanh nghiệp | Quy trình ISO 9001 | Quy trình ISO 9001 adapted | + Industry-specific controls |
| Xây dựng | Bản thiết kế nhà tiêu chuẩn | Bản thiết kế biệt thự | + Mở rộng diện tích, vật liệu cao cấp |

### Tính chất
- **Inheritance**: B thừa hưởng 100% tính chất của A
- **Extension**: B thêm tính chất mới mà A không có
- **Substitutability**: Ở mức cơ bản, B có thể dùng thay A (Liskov Substitution Principle)
- **Evolution path**: Chuỗi A → B → C tạo thành **dòng tiến hóa**

### Liên kết vòng đời
Generalization là kết quả tự nhiên của giai đoạn **EVOLVE** (giai đoạn 5):
```
System v1.0 (A)
   └── EVOLVE → System v2.0 (B extends A)
                   └── EVOLVE → System v3.0 (C extends B)
```

---

## ④ PEER INTERACTION — Tương Tác Ngang Hàng

> **"A và B tương tác ngang hàng, cả hai nằm trong hệ thống C."**

### Ký hiệu
```
    ┌──── C (Context) ────┐
    │  A ◄──────► B       │
    └─────────────────────┘
```

### Ví dụ cross-domain

| Miền | System C (Context) | System A | System B | Protocol |
|------|-------------------|----------|----------|----------|
| Phần mềm | Microservice Cluster | Order Service | Payment Service | REST / gRPC |
| Phần mềm | Operating System | Process A | Process B | IPC / Shared Memory |
| Doanh nghiệp | Công ty | Phòng Sales | Phòng Marketing | Meeting / Email / CRM |
| Doanh nghiệp | Supply Chain | Nhà sản xuất | Nhà phân phối | Contract / PO |
| Xây dựng | Ngôi nhà | Hệ thống điện | Hệ thống nước | Ống luồn / Hộp kỹ thuật |

### Tính chất
- **Bidirectional**: A ảnh hưởng B VÀ B ảnh hưởng A
- **Context-dependent**: Tương tác chỉ có ý nghĩa trong ngữ cảnh C
- **Protocol**: C đặt ra quy tắc tương tác (contract, interface, SLA)
- **Symmetric coupling**: Mức phụ thuộc tương đương hai chiều

### Sequence Diagram mẫu
```mermaid
sequenceDiagram
    participant A as System A
    participant C as Context C (Protocol Provider)
    participant B as System B

    A->>C: Register
    B->>C: Register
    C-->>A: Protocol rules
    C-->>B: Protocol rules
    A->>B: Request (via protocol)
    B-->>A: Response (via protocol)
```

---

## ⑤ DEPENDENCY — Phụ Thuộc (Một Chiều)

> **"A cần B để hoạt động. B không biết đến A. Nếu B thay đổi → A bị ảnh hưởng."**

### Ký hiệu
```
A ┄┄depends on┄┄▷ B    (A needs B, B doesn't know A)
```

### Ví dụ cross-domain

| Miền | System A (Client) | System B (Supplier) | B thay đổi → A? |
|------|------------------|--------------------|--------------------|
| Phần mềm | Web App | Database Engine | ✅ DB schema change → App breaks |
| Phần mềm | Service A | Shared Library v2.3 | ✅ Library update → A cần adapt |
| Doanh nghiệp | Nhà máy | Nhà cung cấp nguyên liệu | ✅ Giá tăng → Chi phí tăng |
| Doanh nghiệp | Phòng Sales | Hệ thống CRM | ✅ CRM outage → Sales bị chặn |
| Xây dựng | Ngôi nhà | Lưới điện quốc gia | ✅ Mất điện → Nhà mất chức năng |

### Tính chất
- **Asymmetric**: A → B, nhưng B ≠→ A
- **Risk propagation**: Sự cố ở B lan truyền sang A (cascading failure)
- **Change impact**: Thay đổi B có thể phá vỡ A
- **Inversion principle**: **Dependency Inversion** (SOLID-D) — phụ thuộc vào abstraction, không phụ thuộc concrete

### ⚠️ Khác với Peer Interaction

| Aspect | Dependency (⑤) | Peer Interaction (④) |
|--------|----------------|---------------------|
| Hướng | 1 chiều (A→B) | 2 chiều (A↔B) |
| B biết A? | ❌ Không | ✅ Có |
| Đối xứng? | ❌ Bất đối xứng | ✅ Đối xứng |
| Rủi ro | Cascading downward | Mutual influence |

---

## ⑥ GENESIS — Sinh

> **"A tạo ra B. B khác loại với A. B mang dấu ấn cấu trúc (DNA) của A."**

### Ký hiệu
```
A ═══creates═══► B    (A gives birth to B, different type)
```

### Ví dụ cross-domain

| Miền | System A (Creator) | System B (Product) | DNA truyền lại |
|------|-------------------|-------------------|--------------------|
| Phần mềm | CI/CD Pipeline | Deployed Application | Pipeline config → App structure |
| Phần mềm | Compiler | Executable Binary | Source code structure → Binary layout |
| Phần mềm | Code Generator | Generated Code | Template structure → Output structure |
| Doanh nghiệp | Bộ phận R&D | Sản phẩm mới | Research findings → Product features |
| Doanh nghiệp | Công ty mẹ | Công ty con | Governance → Org structure |
| Xây dựng | Quy trình thi công | Ngôi nhà hoàn thiện | Process quality → Build quality |

### Tính chất
- **Temporal precedence**: A tồn tại trước B
- **DNA transfer**: B mang dấu ấn cấu trúc của A
- **Type difference**: A và B khác loại (pipeline ≠ application)
- **Independence**: A tiếp tục tồn tại sau khi B ra đời
- **Repeatability**: A có thể sinh ra nhiều B (B1, B2, B3...)

### ⚠️ Khác với Generalization

| Aspect | Genesis (⑥) | Generalization (③) |
|--------|-------------|-------------------|
| A và B cùng loại? | ❌ Khác loại | ✅ Cùng loại |
| B kế thừa tính chất A? | Chỉ "DNA" | Kế thừa 100% |
| Ví dụ | CI/CD → App | App v1 → App v2 |

---

## ⑦ REALIZATION — Hiện Thực Hóa

> **"A là implementation cụ thể của một specification/interface/contract I."**

### Ký hiệu
```
A ┄┄realizes┄┄▷ I    (A implements specification I)
B ┄┄realizes┄┄▷ I    (B also implements specification I)
```

### Ví dụ cross-domain

| Miền | Interface / Spec I | Implementation A | Implementation B |
|------|-------------------|-----------------|-----------------|
| Phần mềm | `PaymentGateway` interface | `StripePayment` | `PayPalPayment` |
| Phần mềm | OpenAPI Spec | Node.js Server | Python Server |
| Doanh nghiệp | ISO 9001 Standard | Quy trình QC của Công ty X | Quy trình QC của Công ty Y |
| Doanh nghiệp | Franchise Contract | Chi nhánh Hà Nội | Chi nhánh HCM |
| Xây dựng | Bản vẽ thiết kế | Ngôi nhà thực tế #1 | Ngôi nhà thực tế #2 |

### Tính chất
- **Many-to-one**: Nhiều implementation cho 1 spec
- **Substitutability**: Có thể thay A bằng B nếu cả hai realize cùng I
- **Contract enforcement**: I đặt ra quy tắc mà A phải tuân theo
- **Design-Build bridge**: Realization là cầu nối giữa DESCRIBE (thiết kế) và BUILD (xây dựng)

### Sequence Diagram mẫu
```mermaid
sequenceDiagram
    participant Designer as Designer
    participant I as Specification I
    participant A as Implementation A
    participant B as Implementation B

    Designer->>I: Define contract
    A->>I: I will implement this
    B->>I: I will also implement this
    
    Note over A,B: Both A and B satisfy I
    Note over A,B: Client can use A or B interchangeably
```

---

## Lifecycle-Relationship Mapping

Mỗi giai đoạn trong vòng đời kích hoạt/thiết lập các loại quan hệ khác nhau:

| Giai đoạn | Quan hệ được thiết lập | Giải thích |
|-----------|----------------------|------------|
| **1. IDEATE** | ⑤ Dependency | Xác định: hệ thống cần phụ thuộc gì? |
| **2. DESCRIBE** | ① Composition, ⑦ Realization | Thiết kế cấu trúc bên trong + interface/contract |
| **3. BUILD** | ⑥ Genesis, ① Composition | Sinh ra hệ thống mới + lắp ráp các component |
| **4. RUN** | ④ Peer Interaction | Tương tác runtime với các hệ thống ngang hàng |
| **5. EVOLVE** | ③ Generalization | Phiên bản mới kế thừa phiên bản cũ |
| **6. RETIRE** | ② Aggregation → dismantled | Các thành phần tái sử dụng được tách ra |

---

*Nguồn: SysML v2 (OMG), UML 2.5, Bertalanffy (1968), INCOSE SE Handbook*
*→ Quay lại: [README.md](../README.md)*
