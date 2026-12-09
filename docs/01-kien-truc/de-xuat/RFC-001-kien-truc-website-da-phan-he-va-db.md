# RFC-001: Chuyển đổi sang Kiến trúc Website Đa Phân hệ & Lưu trữ Lai

- **Trạng thái:** Đã chốt vào [Kiến trúc v2.0](../phien-ban/v2.0-kien-truc-phan-he-hop-nhat.md)
- **Người đề xuất:** Đội ngũ Kỹ thuật THL
- **Ngày tạo:** 2026-12-09
- **Phân hệ liên quan:** `core`, `etax` *(mở rộng tiếp `bank`, `amis`, `audit`, `cflow`, `portal`)*

---

## 1. Bối cảnh & Vấn đề
1. Sản phẩm chuyển sang mô hình **Website thương mại (Web-First)** bán cho nhiều doanh nghiệp, cần mở rộng nhiều phân hệ kế toán độc lập mà không làm ảnh hưởng các tính năng đang chạy.
2. Dịch vụ đồng bộ dữ liệu Thuế chạy hàng ngày trên Server sẽ làm dung lượng lưu trữ phình to nhanh chóng nếu giữ toàn bộ hóa đơn, tệp XML/PDF tại cơ sở dữ liệu trung tâm.

---

## 2. Phương án đề xuất (Tóm tắt)
1. **Kiến trúc Modular Monolith + Lazy-load:** Tổ chức Backend `.NET 10` theo từng Module độc lập (mỗi phân hệ 1 PostgreSQL Schema riêng) và Frontend `Angular 20` tải động theo phân hệ được cấp quyền.
2. **Lưu trữ Lai 4 Tầng (Đẩy dữ liệu nặng về phía người dùng):**
   - **Server (`Central PostgreSQL`):** Chỉ lưu tài khoản, phân quyền, lịch đồng bộ và bảng mục lục `SyncManifest` siêu nhẹ.
   - **Google Drive Khách hàng (`drive.file`):** Lưu toàn bộ gói đồng bộ hàng đêm và tệp gốc `.xml`, `.pdf`, `.xlsx`.
   - **Trình duyệt (`PGlite` trên `OPFS`):** Chạy PostgreSQL WebAssembly ngay trên trình duyệt để lọc/tra cứu 0ms, giữ nguyên cú pháp PostgreSQL.
   - **Máy khách (`Documents\TroLyKeToan_THL`):** Xuất tệp thật và bản sao lưu cục bộ, dùng được trên mọi máy (kể cả máy chỉ có ổ `C:`).
3. **Tự động cập nhật kiến trúc (`Live Version Handshake`):** Dùng `SignalR` và HTTP Header để máy khách tự nâng cấp bảng `PGlite` và giao diện ngay khi Server thay đổi.

---

## 3. So sánh & Chốt phương án

| Phương án | Ưu điểm | Nhược điểm | Kết luận |
| :--- | :--- | :--- | :--- |
| **Lưu toàn bộ tại Server** | Dễ quản lý tập trung. | Chi phí DB & ổ cứng tăng vọt khi nhiều công ty dùng; dễ nghẽn truy vấn. | Không chọn |
| **Đổi DB máy khách sang SQLite** | Nhẹ, phổ biến. | Phải viết lại toàn bộ cú pháp PostgreSQL (`ENUM`, `JSONB`, `NUMERIC`). | Không chọn |
| **Website + `PGlite` + Google Drive Relay** | Giữ nguyên SQL PostgreSQL, 0 cài đặt, Server không phình, mượt như Desktop. | Cần cơ chế đồng bộ phiên bản Schema giữa Server và trình duyệt. | **Đã chọn (`v2.0`)** |

---

## 4. Lộ trình áp dụng
Thực hiện khởi đầu trên phân hệ **`etax`** ([1-hoa-don-dien-tu](../../02-tinh-nang/1-hoa-don-dien-tu/README.md)) trước khi nhân bản sang các phân hệ kế toán khác theo chi tiết tại [Kiến trúc v2.0](../phien-ban/v2.0-kien-truc-phan-he-hop-nhat.md).
