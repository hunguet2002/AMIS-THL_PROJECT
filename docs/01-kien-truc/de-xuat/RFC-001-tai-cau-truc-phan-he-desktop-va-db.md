# RFC-001: Tái cấu trúc ứng dụng WPF và Database theo mô hình Phân hệ (thay thế định danh `fdi`)

- **Trạng thái:** Đang xem xét (Đã có quyết định quy ước tên tại [ADR-001](../quyet-dinh/ADR-001-quy-uoc-phan-he-va-db-schema.md))
- **Người đề xuất:** Đội ngũ Kỹ thuật
- **Ngày tạo:** 2026-12-09
- **Phân hệ liên quan:** `core`, `etax`, Desktop WPF (`FdiEInvoiceSuite` hiện tại), PostgreSQL

---

## 1. Bối cảnh & Vấn đề
Ứng dụng WPF hiện tại được xây dựng lại với nghiệp vụ lấy hóa đơn điện tử, tờ khai thuế tương tự công cụ FDI cũ nên đang mang tên `FdiEInvoiceSuite` và lưu bảng trên PostgreSQL dưới schema `fdi.<tên_bảng>`.

Khi quy hoạch thành hệ thống lớn gồm nhiều mảng nghiệp vụ (Hóa đơn, Tờ khai thuế, Hải quan, Đối soát ngân hàng, Đồng bộ MISA AMIS), việc giữ tên `fdi` gây ra 3 vấn đề:
1. Tên schema `fdi` không thể hiện được ranh giới nghiệp vụ, khiến tất cả bảng mới đều bị dồn chung vào một schema duy nhất.
2. Khó tách các phân hệ độc lập trên giao diện và mã nguồn WPF khi muốn bật/tắt hoặc nâng cấp từng phân hệ riêng.
3. Thiếu quy tắc đặt tên nhất quán giữa tài liệu đặc tả, code C# và PostgreSQL.

---

## 2. Phương án đề xuất

### 2.1. Tổ chức lại Solution WPF theo kiến trúc Modular
```text
DesktopSuite/
├── <TenApp>.Shell.Wpf/             # Khung cửa sổ chính, Đăng nhập, Chọn Công ty (MST), Điều hướng Module
├── <TenApp>.Core/                  # Hợp đồng giao tiếp chung, Cấu hình, Quản lý Công ty -> Schema: core.*
├── Modules/
│   ├── <TenApp>.Modules.ETax/      # Phân hệ Hóa đơn điện tử & Tờ khai thuế -> Schema: etax.*
│   └── <TenApp>.Modules.AmisSync/  # (Mở rộng sau) Công cụ đồng bộ MISA tại máy trạm -> Schema: amis.*
└── <TenApp>.Migrator/              # Công cụ quản lý phiên bản Database Schema tự động
```

### 2.2. Tách bạch Database Schema trên PostgreSQL
- Chuyển các bảng danh mục doanh nghiệp, cấu hình tài khoản cổng thuế dùng chung về **`core.*`**.
- Chuyển toàn bộ bảng hóa đơn mua vào/bán ra, chi tiết dòng hàng, tệp đính kèm XML/PDF và các bảng tờ khai thuế mới về **`etax.*`**.

---

## 3. Đánh đổi giữa các phương án

| Phương án | Ưu điểm | Nhược điểm | Kết luận |
| :--- | :--- | :--- | :--- |
| **PA1:** Giữ 1 schema chung, chỉ đổi chữ `fdi` sang tên app mới | Sửa code rất nhanh. | Sau này thêm Ngân hàng, Tờ khai, MISA vẫn bị nhồi chung hàng chục bảng vào 1 schema. | Loại |
| **PA2 (Chọn):** Chia Schema theo Phân hệ nghiệp vụ (`core`, `etax`, `bank`, `amis`...) | Rõ ràng ranh giới dữ liệu, phân quyền DB dễ, mở rộng phân hệ mới theo đúng 1 khuôn mẫu. | Cần viết script migrate dữ liệu từ `fdi.*` sang `core.*` và `etax.*`. | **Đề xuất chọn** |
| **PA3:** Mỗi phân hệ tách hẳn 1 Database vật lý riêng (Microservices) | Cô lập tuyệt đối. | Quá phức tạp khi join báo cáo theo công ty (MST) và tốn chi phí vận hành VPS. | Chưa cần thiết |

---

## 4. Kế hoạch chuyển đổi an toàn
1. Tạo schema `core` và `etax` mới song song với `fdi`.
2. Cập nhật `Migrator` để copy toàn bộ dữ liệu hiện có từ `fdi.*` sang bảng tương ứng ở `core.*` / `etax.*` và kiểm tra khớp 100% số lượng bản ghi.
3. Cập nhật Repository trong WPF trỏ sang hằng số schema mới (`DbSchemas.Core = "core"`, `DbSchemas.ETax = "etax"`).
4. Sau 1 chu kỳ vận hành ổn định, đóng băng và xóa schema `fdi` cũ.
