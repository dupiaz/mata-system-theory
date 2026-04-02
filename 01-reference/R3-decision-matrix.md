# R3 — Decision Matrix: Khi Nào Dùng Quan Hệ Nào?
### *Bảng quyết định cho 7 quan hệ giữa các hệ thống*

---

> **Cách dùng**: Khi thiết kế hệ thống (giai đoạn DESCRIBE), sử dụng bảng này để chọn đúng loại quan hệ giữa 2 thành phần.

---

## 1. Decision Tree Tổng Quát

```mermaid
graph TD
    Q1{"A tạo ra B?"} -->|Có| Q1a{"A và B<br/>cùng loại?"}
    Q1a -->|"Có (is-a)"| R3["③ Generalization"]
    Q1a -->|"Không (khác loại)"| R6["⑥ Genesis"]
    
    Q1 -->|Không| Q2{"B nằm<br/>bên trong A?"}
    Q2 -->|Có| Q2a{"B chết khi<br/>A chết?"}
    Q2a -->|Có| R1["① Composition"]
    Q2a -->|Không| R2["② Aggregation"]
    
    Q2 -->|Không| Q3{"A và B<br/>tương tác?"}
    Q3 -->|Có| Q3a{"Tương tác<br/>đối xứng?"}
    Q3a -->|"Có (A↔B)"| R4["④ Peer Interaction"]
    Q3a -->|"Không (A→B)"| R5["⑤ Dependency"]
    
    Q3 -->|"B implements I"| R7["⑦ Realization"]
    
    style R1 fill:#e74c3c,color:#fff
    style R2 fill:#e67e22,color:#fff
    style R3 fill:#f1c40f,color:#000
    style R4 fill:#2ecc71,color:#fff
    style R5 fill:#3498db,color:#fff
    style R6 fill:#9b59b6,color:#fff
    style R7 fill:#1abc9c,color:#fff
```

---

## 2. Ma Trận Quyết Định Chi Tiết

### Composition (①) vs Aggregation (②) — "Chứa" nhưng khác cách

| Khi nào? | Chọn | Thay vì | Tiêu chí quyết định | Ví dụ |
|----------|------|---------|---------------------|-------|
| B chết khi A chết | ① Composition | ② Aggregation | **Lifecycle coupling** | Class → Private field |
| B dùng ở nhiều nơi | ② Aggregation | ① Composition | **Reusability** | Docker Compose → PostgreSQL |
| B chỉ thuộc 1 A | ① Composition | ② Aggregation | **Exclusive ownership** | Phòng ngủ → Ngôi nhà |
| B có thể swap dễ | ② Aggregation | ① Composition | **Loose coupling** | Dự án → Nhân viên |
| A gắn identity B | ① Composition | ② Aggregation | **Identity dependency** | Monolith → Internal module |
| B có lifecycle riêng | ② Aggregation | ① Composition | **Independent lifecycle** | Tập đoàn → Công ty thành viên |

**Quy tắc ngón cái**: *Nếu bạn xóa A, B có sống được không?*
- Không → **Composition**
- Có → **Aggregation**

---

### Genesis (⑥) vs Generalization (③) — "Tạo ra" nhưng khác cách

| Khi nào? | Chọn | Thay vì | Tiêu chí quyết định | Ví dụ |
|----------|------|---------|---------------------|-------|
| A tạo B, B **khác loại** | ⑥ Genesis | ③ Generalization | **Type difference** | CI/CD Pipeline → Application |
| A → B, B **cùng loại** | ③ Generalization | ⑥ Genesis | **Same-type evolution** | REST API v1 → REST API v2 |
| B kế thừa 100% A | ③ Generalization | ⑥ Genesis | **Full inheritance** | Base class → Derived class |
| B chỉ mang "DNA" A | ⑥ Genesis | ③ Generalization | **Partial transfer** | Quy trình TC → Ngôi nhà |
| A tạo nhiều B giống nhau | ⑥ Genesis | ③ Generalization | **Repeatability** | Factory → Products |
| B là phiên bản tốt hơn A | ③ Generalization | ⑥ Genesis | **Evolution** | iPhone 14 → iPhone 15 |

**Quy tắc ngón cái**: *A và B có cùng "loại" không?*
- Cùng loại (App v1 → App v2) → **Generalization**
- Khác loại (Pipeline → App) → **Genesis**

---

### Peer Interaction (④) vs Dependency (⑤) — "Kết nối" nhưng khác hướng

| Khi nào? | Chọn | Thay vì | Tiêu chí quyết định | Ví dụ |
|----------|------|---------|---------------------|-------|
| A ↔ B, cả hai biết nhau | ④ Peer Interaction | ⑤ Dependency | **Bidirectional** | Order Service ↔ Payment Service |
| A → B, B không biết A | ⑤ Dependency | ④ Peer Interaction | **Asymmetric** | Web App → npm library |
| Thay đổi B ảnh hưởng A | ⑤ Dependency | ④ Peer Interaction | **Change impact unidirectional** | Nhà → EVN |
| Thay đổi bất kỳ bên nào ảnh hưởng bên kia | ④ Peer Interaction | ⑤ Dependency | **Mutual influence** | Phòng Sales ↔ Phòng Marketing |
| A và B cùng level (ngang hàng) | ④ Peer Interaction | ⑤ Dependency | **Same hierarchy level** | Microservice A ↔ Microservice B |
| A dùng B như utility/library | ⑤ Dependency | ④ Peer Interaction | **Consumer-provider** | App → Database Engine |

**Quy tắc ngón cái**: *B có biết A tồn tại không?*
- Có → **Peer Interaction** (đối xứng)
- Không → **Dependency** (bất đối xứng)

---

### Realization (⑦) — Khi nào dùng?

| Khi nào? | Chọn Realization | Ví dụ |
|----------|-----------------|-------|
| Nhiều implementation cho 1 spec | ✅ | `IPayment` ← Stripe, PayPal |
| Muốn swap implementation dễ | ✅ | SLA contract → swap vendor |
| Cần contract enforcement | ✅ | OpenAPI spec → multiple servers |
| Bản vẽ → Công trình thực | ✅ | Blueprint → Actual building |
| A và B không có common spec | ❌ Không dùng | A chỉ depends on B |

---

## 3. Ma Trận So Sánh Nhanh

| Aspect | ① Comp. | ② Aggr. | ③ Gen. | ④ Peer | ⑤ Dep. | ⑥ Gen. | ⑦ Real. |
|--------|---------|---------|--------|--------|--------|--------|---------|
| **Hướng** | A→B | A→B | B→A | A↔B | A→B | A→B | A→I |
| **Coupling** | Chặt | Lỏng | Chặt | Đối xứng | Một chiều | Lỏng | Lỏng |
| **B chết khi A chết?** | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| **Cùng loại?** | N/A | N/A | ✅ | N/A | N/A | ❌ | N/A |
| **B biết A?** | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ |
| **SOLID principle** | — | — | Liskov (L) | — | DIP (D) | — | DIP (D) |
| **MATA lifecycle** | DESCRIBE, BUILD | RETIRE | EVOLVE | RUN | IDEATE | BUILD | DESCRIBE |

---

## 4. Tình Huống Thường Gặp

### "Tôi có 2 services giao tiếp với nhau. Dùng gì?"

```
→ Cả hai biết nhau? 
  Yes → ④ Peer Interaction
  No  → ⑤ Dependency (A depends on B unilaterally)
  
→ Thêm: Có shared spec/interface?
  Yes → Cả hai ⑦ Realize cùng spec I
  No  → Chỉ ④ hoặc ⑤
```

### "Tôi muốn tạo phiên bản mới. Dùng gì?"

```
→ Phiên bản mới cùng loại? (v1 → v2)
  Yes → ③ Generalization
  No  → ⑥ Genesis (tạo sản phẩm khác loại)
```

### "Tôi muốn tổ chức components bên trong hệ thống. Dùng gì?"

```
→ Component có thể tái sử dụng ngoài hệ thống?
  Yes → ② Aggregation
  No  → ① Composition
  
→ Thêm: Component có thể swap?
  Yes → ② Aggregation + ⑦ Realization (define interface)
  No  → ① Composition
```

---

## 5. Anti-Pattern Recovery

| Sai | Đúng ra phải dùng | Dấu hiệu nhận biết |
|-----|-------------------|---------------------|
| Dùng Composition, nhưng B thực ra swap được | **Aggregation** + **Realization** | "Tại sao thay B khó thế?" |
| Dùng Dependency, nhưng thực ra B cũng ảnh hưởng A | **Peer Interaction** | "Tại sao thay đổi A cũng ảnh hưởng B?" |
| Dùng Genesis, nhưng B thực ra cùng loại A | **Generalization** | "Tại sao B không thể thay A?" (LSP violation) |
| Không dùng Realization, nhưng cần swap implementation | **Thêm Realization** | "Tại sao lock-in vendor?" |

---

*Reference v1.0 | MATA Framework Session 02*
*→ Quay lại: [README.md](../README.md) · [F1-seven-relationships.md](../00-foundation/F1-seven-relationships.md)*
