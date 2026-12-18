# Quy ước Phân hệ & Database Schema

**Liên kết quyết định:** [ADR-001: Chuẩn hóa mã phân hệ và Database Schema](quyet-dinh/ADR-001-quy-uoc-phan-he-va-db-schema.md)

Để dự án mở rộng lâu dài, toàn bộ hệ thống áp dụng **quy tắc định danh theo Nghiệp vụ (Domain-driven Module Naming)** thống nhất xuyên suốt 4 tầng: **Tài liệu → Mã tính năng → Namespace mã nguồn → PostgreSQL Schema**.

---

## 1. Bảng ánh xạ Phân hệ chuẩn toàn hệ thống

| Mã Schema (`DB`) | Tên Phân hệ (Tiếng Việt) | Namespace Code (`.NET / WPF / Web`) | Phạm vi trách nhiệm chính | Mã Tính năng |
| :--- | :--- | :--- | :--- | :--- |
| **`core`** | Hệ thống Lõi & Danh mục dùng chung | `*.Core` | Quản lý doanh nghiệp (MST), người dùng, phân quyền, cấu hình kỳ kế toán, nhật ký hệ thống. | Nền tảng |
| **`etax`** | Thuế điện tử, Hóa đơn & Tờ khai | `*.Modules.ETax` | Đồng bộ HĐĐT mua vào/bán ra, tờ khai thuế, thông báo thuế, tải XML/PDF gốc từ cổng Tổng cục Thuế. | `FTR-002`, `FTR-003` |
| **`bank`** | Ngân hàng & Đối soát dòng tiền | `*.Modules.Banking` | Đọc sao kê đa ngân hàng, nhận diện cột, đối chiếu đối tác, kiểm soát chênh lệch số dư, chuyển tiền nội bộ. | `FTR-001` |
| **`amis`** | Kết nối & Đồng bộ MISA AMIS | `*.Modules.Amis` | Sinh 9 tệp Excel chuẩn Import AMIS, đồng bộ danh mục KH/NCC/VTHH, đối chiếu sổ cái và báo cáo tài chính. | `FTR-004` |
| **`audit`** | Kiểm soát Rủi ro & Tuân thủ | `*.Modules.Audit` | Kiểm tra "Số đúng & Số phù hợp", cảnh báo thiếu chứng từ, quỹ tiền mặt âm, hóa đơn rủi ro thuế. | `FTR-005` |
| **`cflow`** | Kế hoạch Thu chi & Hợp đồng | `*.Modules.CashFlow` | Dự kiến thu chi, luồng trình Ban Giám đốc phê duyệt và tự động sinh văn bản/hợp đồng pháp lý. | `FTR-006` |
| **`portal`** | Cổng Khách hàng & Trợ lý AI | `*.Modules.Portal` | Tra cứu công nợ, tồn kho trực tuyến và chatbot AI hỏi đáp số liệu tiếng Việt. | `FTR-007` |

---

## 2. Quy tắc đặt tên đối tượng dưới PostgreSQL

1. **Bắt buộc dùng Schema theo phân hệ:** Không đặt bảng nghiệp vụ trực tiếp ở schema `public`.
   - *Đúng:* `core.companies`, `etax.invoices`, `etax.invoice_items`, `etax.tax_declarations`, `bank.statements`, `amis.export_batches`.
   - *Không dùng:* `public.tbl_hoadon`.
2. **Định dạng tên bảng và cột:**
   - Sử dụng `snake_case` chữ thường trên PostgreSQL để tránh lỗi phân biệt hoa/thường và dấu ngoặc kép khi viết truy vấn SQL.
   - Tên bảng ở dạng danh từ số nhiều tiếng Anh (`invoices`, `declarations`, `partners`).
   - Khóa ngoại tham chiếu chéo giữa các phân hệ chỉ được trỏ về **`core`** (ví dụ `company_id` tham chiếu `core.companies(id)`), hạn chế phụ thuộc vòng giữa các phân hệ nghiệp vụ.
3. **Cột kiểm toán bắt buộc trên bảng nghiệp vụ:**
   - `id` (UUID hoặc `BIGSERIAL`), `company_id` (liên kết doanh nghiệp/MST), `created_at`, `updated_at`, `source_type` (nguồn dữ liệu: `gdt_portal`, `excel_upload`, `amis_sync`...).

---

## 3. Quy tắc mở rộng khi có Phân hệ mới

Khi nghiệp vụ kế toán phát sinh mảng mới (ví dụ: Hải quan XNK hoặc Bảo hiểm xã hội - Tiền lương):
1. Chọn mã phân hệ ngắn gọn **3–6 ký tự** không trùng từ khóa SQL (ví dụ: `customs` hoặc `cus` cho Hải quan; `payroll` hoặc `hr` cho Lương & BHXH).
2. Tạo thư mục đặc tả tương ứng trong [`docs/02-tinh-nang/`](../02-tinh-nang/README.md).
3. Khai báo Module độc lập trong Solution WPF/Backend (`*.Modules.<ModuleName>`) gắn với hằng số Schema tương ứng.

---

## 4. Đồng bộ cấu trúc từ DB Master trên Server (`HUNG_DB4`) xuống `PGlite` máy khách (kiểm tra 2026-12-18)

- **Bản `main(server)` trên SQL Server (`HUNG_DB4`):** `SqlMasterSchemaRepository` tự động khởi tạo CSDL `HUNG_DB4` (suy dẫn tự động từ `MasterDb` hoặc `IdentityDb` để tương thích cấu hình VPS hiện hành) với tập lệnh idempotent `Server/BuildingBlocks/Architecture/Sql/001_init_hung_db4.sql`. `HUNG_DB4` chứa:
  - Schema quản trị `meta` (`meta.SystemState`, `meta.Modules`, `meta.ClientSchemaMigrations`, `meta.SchemaTableCatalog`, `meta.SchemaColumnCatalog`, `meta.SyncStreamCatalog`, `meta.ClientNodeTelemetry`).
  - Đầy đủ 7 schema nghiệp vụ chuẩn ADR-001 (`core`, `etax`, `bank`, `amis`, `audit`, `cflow`, `portal`) với 28+ bảng gốc đặt tên `snake_case` khớp 1-1 với cấu trúc `PGlite` trên trình duyệt máy khách.
- **Tự động phát hiện thay đổi cấu trúc & đẩy DDL tăng dần (`Schema v4+`):**
  - Khi thêm phân hệ/bảng mới qua `IClientMigrationProvider`, qua API quản trị `POST /api/system/architecture/migrations` (`OWNER`), hoặc khi thêm trực tiếp bảng/cột mới vào 7 schema trên `HUNG_DB4` (được `MasterSchemaSyncBackgroundService` quét định kỳ 25 giây hoặc kích hoạt ngay qua `POST /api/system/architecture/sync-master`), Server tự động sinh kịch bản PostgreSQL idempotent (`CREATE SCHEMA IF NOT EXISTS`, `CREATE TABLE IF NOT EXISTS`, `ALTER TABLE ... ADD COLUMN IF NOT EXISTS`), tăng `DbSchemaVersion` và phát tín hiệu qua HTTP Header `X-Schema-Version` cùng SignalR `/hubs/system-architecture` (`ArchitectureUpdated`).
  - Trên máy khách, `ArchitectureSyncService` và `PgliteVaultService` đối chiếu `MAX(version)` trong bảng `public.schema_migrations` của từng kho `idb://thl-etax-<MST>` ở ổ `C:`, tự kéo các kịch bản DDL mới (`GET /api/system/architecture/client-migrations?fromVersion=...`) và nâng cấp trực tiếp cấu trúc bảng cục bộ mà không làm mất dữ liệu đã lưu.
