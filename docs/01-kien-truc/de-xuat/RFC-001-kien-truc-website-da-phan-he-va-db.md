# RFC-001: Kiến trúc Hệ thống Website Kế toán Thương mại Đa Phân hệ & Lưu trữ Lai THL

- **Trạng thái:** Đề xuất phê duyệt
- **Người đề xuất:** Đội ngũ Kỹ thuật THL
- **Ngày tạo:** 2026-12-09
- **Phân hệ liên quan:** `core`, `etax`, `bank`, `amis`, `audit`, `cflow`, `portal`
- **Nền tảng & Công nghệ:** Website SaaS (`Angular 20` | `PGlite WebAssembly / OPFS` | `.NET 10` | `PostgreSQL Multi-Schema` | `SignalR` | `Google Drive API`)

---

## 1. Mục tiêu Kiến trúc

1. **Tập trung 100% trên Website:** Người dùng truy cập trực tiếp qua trình duyệt mà không cần cài đặt phần mềm; mọi bản cập nhật tính năng có hiệu lực đồng loạt cho toàn bộ khách hàng doanh nghiệp sử dụng nền tảng THL.
2. **Mở rộng không giới hạn số lượng phân hệ:** Chuẩn hóa quy trình nghiệp vụ từ đội ngũ kế toán THL thành các phân hệ độc lập (`core`, `etax`, `bank`, `amis`, `audit`, `cflow`, `portal`...). Phát triển hoặc nâng cấp phân hệ mới không ảnh hưởng đến các phân hệ đang vận hành.
3. **Đồng bộ tự động trên Server nhưng không làm phình hạ tầng:** Tác vụ đồng bộ cổng Thuế chạy định kỳ hàng ngày trên Server, sau đó chuyển thẳng dữ liệu sang kho lưu trữ của khách hàng, giữ dung lượng DB trung tâm ở mức tối thiểu để mở rộng lên quy mô hàng trăm nghìn doanh nghiệp / hàng triệu người dùng.
4. **Hiệu năng thao tác tương đương ứng dụng Desktop:** Xử lý truy vấn dữ liệu lớn trực tiếp tại trình duyệt bằng động cơ PostgreSQL WebAssembly (`PGlite`) kết hợp giao diện cuộn ảo (`Virtual Scrolling`), loại bỏ độ trễ mạng khi tra cứu và lập báo cáo.

---

## 2. Kiến trúc Mở rộng Đa Phân hệ (Modular Monolith & Clean Architecture)

Hệ thống tổ chức theo mô hình **Modular Monolith** ở Backend và **Lazy-Loaded Feature Modules** ở Frontend. Khi một phân hệ có tải đột biến, phân hệ đó có thể tách riêng thành Microservice độc lập mà không cần viết lại logic nghiệp vụ.

```mermaid
flowchart LR
  subgraph Client["Trình duyệt Web THL (Angular 20)"]
    Shell["App Shell (Auth, Tenant, Menu gói cước)"]
    LocalPG["PGlite trên OPFS + Thư mục Documents"]
    Modules["Các Phân hệ Lazy-load (etax, bank, amis, audit...)"]
    Shell --> Modules
    Modules <--> LocalPG
  end

  Client <-->|"HTTPS API + SignalR"| API[".NET 10 Modular Monolith API"]

  subgraph Server["Hạ tầng Backend THL"]
    API --> Core["BuildingBlocks (core: Auth, Tenant, RuleEngine, VersionSync)"]
    API --> BizModules["Modules (etax, bank, amis, audit, cflow, portal)"]
    Worker["TaxSyncWorker (Tiến trình đồng bộ Thuế độc lập)"]
  end

  API & Worker <--> CentralDB[("Central PostgreSQL + Redis\n(Tài khoản, Quyền, Cấu hình, Mục lục đồng bộ)")]
  Worker -->|"Đẩy gói dữ liệu & XML/PDF"| Drive["Google Drive Công ty Khách hàng"]
  Drive <-->|"Tải gói dữ liệu mới (Delta)"| LocalPG
```

- **Backend (`.NET 10`):** Mỗi phân hệ nằm trong một thư mục độc lập (`Server/Modules/<Module>`), chia rõ 4 lớp `Domain`, `Application`, `Infrastructure`, `Endpoints` và quản lý PostgreSQL Schema riêng biệt (`core.*`, `etax.*`, `bank.*`, `amis.*`, `audit.*`, `cflow.*`, `portal.*`). Các phân hệ không truy cập chéo bảng DB nội bộ của nhau mà giao tiếp qua `Contracts` hoặc `Event Bus`.
- **Frontend (`Angular 20`):** Tách khung điều hướng (`AppShell` ~150KB) khỏi các phân hệ nghiệp vụ. Trình duyệt chỉ tải mã nguồn của phân hệ khi người dùng mở phân hệ đó và tổ chức (`Tenant`) có quyền sử dụng theo gói cước.
- **Đóng gói quy trình kế toán THL:** Các chuẩn mực cố định (Thông tư 200/133, cấu trúc XML Tổng cục Thuế, cân đối Nợ/Có) được cài đặt trong lớp `Domain` có kiểm thử tự động; các quy tắc định khoản và kiểm soát số liệu linh hoạt được quản lý qua `RuleEngine` (cấu hình JSON có phiên bản).
- **Cách ly dữ liệu Đa khách hàng (`Multi-Tenancy`):** Phân tách chặt chẽ `TenantId` (tổ chức mua phần mềm) và `CompanyTaxCode` (doanh nghiệp/MST). Mọi truy vấn xác thực quyền từ JWT trên Server.

---

## 3. Cơ chế Lưu trữ & Đồng bộ Dữ liệu trên Website

Giải pháp phân bổ dữ liệu thành 4 tầng để vừa đảm bảo chạy lịch đồng bộ Thuế tự động trên Server, vừa triệt tiêu chi phí lưu trữ phình to theo thời gian:

| Tầng lưu trữ | Nơi lưu | Dữ liệu lưu trữ | Mục đích kỹ thuật |
| :--- | :--- | :--- | :--- |
| **1. Central DB** | PostgreSQL trên Server THL (`core.*`) | Tài khoản, phân quyền `Tenant`, lịch chạy đồng bộ, `RefreshToken` mã hóa AES-256 và bảng mục lục `SyncManifest` (~100 byte/gói). | Quản trị SaaS và điều phối đồng bộ; dung lượng nhỏ và ổn định lâu dài. |
| **2. Cloud Khách hàng** | Google Drive của Công ty (`scope: drive.file`) | Gói dữ liệu đồng bộ hàng ngày (`.json.gz`), toàn bộ file gốc `.xml`, `.pdf`, bảng kê `.xlsx` và bản sao lưu DB định kỳ. | Đẩy 95–99% dung lượng lưu trữ nặng về kho riêng của khách hàng. |
| **3. DB Trình duyệt** | `PGlite` trên vùng `OPFS` (`C:\Users\<User>\AppData\...`) | Động cơ PostgreSQL thật chạy bằng WebAssembly trong trình duyệt (tách riêng mỗi Mã số thuế 1 DB). | Giữ nguyên 100% cấu trúc Schema (`etax.*`, `bank.*`...) và kiểu số tiền `NUMERIC` của PostgreSQL; tốc độ lọc 100.000 dòng đạt 2–10ms mà không gọi lại Server. |
| **4. File Cục bộ** | `C:\Users\<User>\Documents\TroLyKeToan_THL\<MST>\` | Bản xuất file thật `.xml`, `.pdf`, `.xlsx` và bản sao lưu `PGlite` qua chuẩn `File System Access API`. | Tương thích mọi máy tính (kể cả máy chỉ có ổ `C:`, không cần quyền Admin); khôi phục tức thì nếu trình duyệt bị xóa cache. |

### Luồng vận hành đồng bộ
1. **Đồng bộ tự động ban đêm (Server Relay):** Tiến trình `TaxSyncWorker` chạy độc lập với Web API, tự động lấy hóa đơn và tờ khai mới từ cổng Thuế vào RAM, đóng gói nén `.json.gz` kèm file `.xml/.pdf` đẩy thẳng lên Google Drive khách hàng thông qua `Refresh Token`, ghi 1 dòng mục lục vào `SyncManifest` rồi giải phóng bộ nhớ trên Server.
2. **Cơ chế dự phòng (TTL Staging 7 ngày):** Trường hợp khách hàng chưa liên kết hoặc đầy Google Drive, Server lưu gói nén vào vùng đệm tạm có thời hạn tự xóa 7 ngày. Ngay khi người dùng mở Website, trình duyệt tải gói dữ liệu về máy khách và gửi xác nhận `ACK` để Server xóa ngay gói tạm.
3. **Làm việc đa người dùng & Đa thiết bị:** Các kế toán trong cùng một công ty liên kết chung thư mục Google Drive doanh nghiệp; các thay đổi phát sinh trong ngày được đồng bộ thời gian thực giữa các trình duyệt qua `SignalR`. Khi đăng nhập trên máy tính mới, trình duyệt tự động kéo bản sao lưu gần nhất và các gói Delta từ Google Drive về `OPFS`.

---

## 4. Tự động Đồng bộ Kiến trúc & Đảm bảo Hiệu năng

- **Tự động cập nhật khi Server thay đổi kiến trúc (`Live Version Handshake`):**
  - Server quản lý 3 chỉ số phiên bản: `AppVersion` (giao diện/API), `DbSchemaVersion` (cấu trúc bảng `PGlite`) và `RuleVersion` (quy tắc kế toán THL), phát tín hiệu qua `SignalR` và HTTP Header trên mọi phản hồi API.
  - Khi `DbSchemaVersion` tăng, trình duyệt máy khách tự động tải script SQL `ALTER/CREATE TABLE` từ Server và nâng cấp bảng `PGlite` trong Transaction trước khi nạp dữ liệu mới.
  - Khi `AppVersion` thay đổi, trình duyệt tự lưu nháp dữ liệu đang nhập vào `OPFS` và tải lại mã giao diện mới, xử lý triệt để tình trạng người dùng mở treo tab trình duyệt nhiều ngày.
- **Kiểm soát hiệu năng chống giật/lag:**
  - Tách riêng tiến trình `TaxSyncWorker` để tác vụ cào Thuế và xuất file lớn không chiếm CPU/RAM của Web API.
  - Mọi truy vấn `PGlite` và giải nén dữ liệu ở máy khách chạy trên luồng nền (`Web Worker`), kết hợp bảng `Virtual Scrolling` chỉ vẽ các dòng hiển thị trên màn hình.
  - Áp dụng bộ điều tiết tốc độ (`Rate Limiter`) và xoay vòng IP ở cụm Worker khi kết nối với cổng Tổng cục Thuế.

---

## 5. Quy trình CI/CD Tự động hóa

- **Continuous Integration (CI):** Tự động kích hoạt khi đẩy mã nguồn; thực thi kiểm thử công thức nghiệp vụ (`dotnet test`), kiểm thử kiến trúc chặn gọi chéo giữa các phân hệ (`NetArchTest`) và kiểm tra biên dịch Production của `Angular 20`. Chặn gộp mã nếu phát sinh lỗi ở bất kỳ phân hệ hiện hữu nào.
- **Continuous Deployment (CD):**
  - Nhánh `develop` tự động triển khai lên môi trường **Staging** phục vụ bộ phận kế toán THL nghiệm thu quy trình.
  - Tag phiên bản `v*.*.*` trên nhánh `main` tự động triển khai bản Web tĩnh lên CDN/Web Server và cập nhật `.NET 10 API` + `TaxSyncWorker` kèm kiểm tra `Health Check` và tự động `Rollback` nếu gặp sự cố. Toàn bộ khóa bảo mật và kết nối DB được quản lý qua kho `Secrets`, không lưu trong mã nguồn.

---

## 6. Lộ trình Triển khai Mở đầu với Phân hệ Thuế & Hóa đơn THL (`etax`)

Sử dụng phân hệ **Hóa đơn điện tử & Kê khai Thuế THL (`THL.Modules.ETax` — Schema `etax.*`)** với nghiệp vụ 7 luồng đồng bộ Thuế, kiểm tra rủi ro nhà cung cấp và kết xuất hồ sơ làm phân hệ chuẩn hóa đầu tiên:

| Giai đoạn | Hạng mục công việc | Đầu ra kỹ thuật |
| :--- | :--- | :--- |
| **Bước 1** | Xây dựng khối nền `core` (`BuildingBlocks`) & Đồng bộ phiên bản | Hoàn thiện `SystemManifest`, `SignalR Version Hub`, kho quản lý Migration SQL cho máy khách và xác thực JWT theo `TenantId`. |
| **Bước 2** | Chuẩn hóa cấu trúc Module `THL.Modules.ETax` & Tách Lazy-load | Quy hoạch toàn bộ API/Service Hóa đơn & Thuế về `Server/Modules/ETax/` (`etax.*`); tách gói tải riêng trên `Angular 20` và áp dụng `Virtual Scroll`. |
| **Bước 3** | Tích hợp `PGlite (OPFS)` & Thư mục `Documents` trên Website | Khởi chạy PostgreSQL WebAssembly theo từng MST trên trình duyệt; kết nối lưu file `.xml/.pdf` và bản sao lưu vào `Documents\TroLyKeToan_THL`. |
| **Bước 4** | Chuyển đổi bộ lập lịch đồng bộ Thuế sang Trạm trung chuyển Google Drive | Tách `TaxSyncWorker` độc lập; đóng gói dữ liệu đồng bộ đẩy thẳng lên Google Drive khách hàng + bảng mục lục `SyncManifest` & Hòm thư tạm TTL 7 ngày. |
| **Bước 5** | Kích hoạt CI/CD & Nhân bản sang các phân hệ tiếp theo | Vận hành pipeline CI/CD tự động; đóng gói khuôn mẫu chuẩn từ `etax` để phát triển nối tiếp các phân hệ `bank`, `amis`, `audit`, `cflow`, `portal`. |
