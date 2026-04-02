# R2 — Ma Trận Đẳng Cấu (Isomorphism Matrix)
### *Bảng tra nhanh: Pattern nào ở miền A áp dụng được cho miền B?*

---

## Cách Đọc Ma Trận

- **Hàng**: Pattern/Concept gốc
- **Cột**: Miền áp dụng (Software, Enterprise, Construction)
- **Ô**: Hiện thực cụ thể của pattern trong từng miền

---

## Ma Trận Chính

### Structural Concepts

| Concept (Abstract) | 💻 Software | 🏢 Enterprise | 🏗️ Construction |
|---------------------|------------|---------------|-----------------|
| **Component** | Class, Service, Module | Phòng ban, Team, BU | Hạng mục KT (điện, nước, kết cấu) |
| **Interface** | API Contract (OpenAPI) | SLA, MOU, Job Description | Bản vẽ kỹ thuật, spec vật liệu |
| **Boundary** | Bounded Context, Namespace | Pháp nhân, P&L ownership | Ranh giới đất, phạm vi thi công |
| **Container** | Process, Docker Container | Division, Department | Tầng, Khối nhà, Khu vực |
| **Dependency** | npm package, import | Nhà cung cấp, Vendor | Nhà cung cấp vật liệu, Hạ tầng |
| **Inheritance** | Class extends, Interface impl | Franchise, Chi nhánh nhượng quyền | Bản vẽ mẫu → Bản vẽ tùy chỉnh |
| **Configuration** | env vars, config files | Chính sách nội bộ, QĐ ban hành | Tiêu chuẩn TCVN, QCVN |

### Behavioral Concepts

| Concept (Abstract) | 💻 Software | 🏢 Enterprise | 🏗️ Construction |
|---------------------|------------|---------------|-----------------|
| **Request/Response** | HTTP, gRPC call | Đề xuất → Phê duyệt | Yêu cầu → Nghiệm thu |
| **Event** | Domain Event, Message | Email thông báo, Slack alert | Báo cáo tiến độ, Biên bản |
| **Feedback Loop** | Monitoring → Auto-scale | KPI Review → Process Fix | Kiểm tra → Sửa → Kiểm tra lại |
| **Pipeline** | CI/CD Pipeline | Quy trình tuyển dụng | Quy trình thi công theo giai đoạn |
| **Transaction** | DB Transaction (ACID) | Hợp đồng ký kết + thanh toán | Nghiệm thu + thanh toán đợt |
| **State Machine** | Order: Created→Paid→Shipped | Nhân viên: Thử việc→Chính thức→Thôi việc | Hạng mục: Chưa thi công→Đang thi công→Hoàn thiện |
| **Queue** | Message Queue (RabbitMQ) | Hàng đợi phê duyệt | Hàng đợi cung ứng vật liệu |

### Lifecycle Concepts

| Concept (Abstract) | 💻 Software | 🏢 Enterprise | 🏗️ Construction |
|---------------------|------------|---------------|-----------------|
| **Ideate** | PRD, RFC | Business Plan | Khảo sát hiện trạng + Brief |
| **Describe** | System Design Doc, C4 | Org Design, SIPOC | Bản vẽ thiết kế, Dự toán |
| **Build** | Code → Test → Package | Recruit → Train → Setup | Mua VL → Thi công → Nghiệm thu |
| **Run** | Deploy → Monitor → Hotfix | GoLive → Daily Ops → Maintenance | Bàn giao → Sử dụng → Bảo trì |
| **Evolve** | Refactor, Major Version | Tái cơ cấu, Digital Transform | Cải tạo, Nâng cấp |
| **Retire** | EOL → Data Migration | Giải thể → Thanh lý | Phá dỡ → Thu hồi |

### Governance Concepts

| Concept (Abstract) | 💻 Software | 🏢 Enterprise | 🏗️ Construction |
|---------------------|------------|---------------|-----------------|
| **Version Control** | Git commit, tag, branch | Document version, Policy version | As-built drawings (bản vẽ hoàn công) |
| **Access Control** | RBAC, OAuth | Phân quyền phê duyệt | Thẻ ra vào công trường |
| **Audit Log** | Application logs, DB audit | Biên bản cuộc họp, Sổ giao dịch | Nhật ký thi công |
| **Rollback** | Git revert, DB restore | Thu hồi quyết định | Tháo dỡ phần lỗi, làm lại |
| **Testing** | Unit test, Integration test | Thử nghiệm, Pilot | Kiểm tra vật liệu, Nghiệm thu |
| **Documentation** | README, API Docs, ADR | SOP, Policy, Contract | Bản vẽ, Hồ sơ hoàn công |
| **Monitoring** | Prometheus, Grafana | Dashboard KPI, Báo cáo định kỳ | Giám sát thi công, Camera |

---

## Cross-Domain Pattern Mapping (Tóm tắt)

| # | Pattern | Nguồn gốc | → Software | → Enterprise | → Construction |
|---|---------|-----------|-----------|--------------|----------------|
| 1 | SRP | SW/SOLID | 1 class = 1 job | 1 dept = 1 capability | 1 system = 1 function |
| 2 | SoC | SW | MVC layers | Front/Middle/Back office | Hệ thống KT tách biệt |
| 3 | Bounded Context | SW/DDD | Microservice boundary | BU with own P&L | Khu vực thi công riêng |
| 4 | Layered Arch | SW | Presentation→Logic→Data | Strategy→Tactical→Ops | Móng→Kết cấu→Hoàn thiện |
| 5 | Observer | SW/GoF | Event Bus, Pub/Sub | Email notifications | Hệ thống cảnh báo |
| 6 | Circuit Breaker | EE→SW | API circuit breaker | Escalation policy | CB/MCB ngắt mạch |
| 7 | Feedback Loop | Cybernetics | Monitor→Scale | KPI→Adjust | Nghiệm thu→Sửa |
| 8 | Factory | SW/GoF | `Factory.create()` | HR recruits to spec | Thầu phụ tìm VL theo spec |
| 9 | Conway's Law | Org→SW | Team = Architecture | Org = System structure | Tổ thầu = Khu vực |
| 10 | VSM | Cybernetics | S1-S5 in software org | S1-S5 in enterprise | S1-S5 in project |
| 11 | Dependency Inv. | SW/SOLID | Interface abstraction | SLA-based contracts | TCVN-based specs |
| 12 | Version Control | SW | Git | Doc versioning | Bản vẽ hoàn công |

---

## Cách Sử Dụng Ma Trận

### Khi gặp vấn đề ở miền A:
1. Xác định vấn đề thuộc **nhóm nào** (Structural / Behavioral / Lifecycle / Governance)
2. Tìm **hàng tương ứng** trong ma trận
3. Nhìn sang **cột của miền B** — xem miền B giải quyết vấn đề tương tự thế nào
4. **Extract** nguyên lý trừu tượng → **Translate** sang ngôn ngữ miền A → **Apply**

### Ví dụ:
> **Vấn đề**: Doanh nghiệp muốn theo dõi mọi thay đổi về chính sách (ai sửa, khi nào, sửa gì)
> 
> 1. Nhóm: **Governance**
> 2. Hàng: **Version Control**
> 3. Cột Software: **Git — commit, diff, blame, tag**
> 4. Apply: Áp dụng Git-like versioning cho policy documents — mỗi thay đổi là 1 "commit" với author + timestamp + diff

---

*→ Quay lại: [README.md](../README.md)*
