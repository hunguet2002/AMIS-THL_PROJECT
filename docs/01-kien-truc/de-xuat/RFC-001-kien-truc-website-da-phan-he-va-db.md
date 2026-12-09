# RFC-001: Kiến trúc Website Kế toán Đa Phân hệ & Lưu trữ Lai THL

- **Trạng thái:** Đã chấp thuận — Chuyển thành [Kiến trúc v2.0](../phien-ban/v2.0-kien-truc-phan-he-hop-nhat.md)
- **Người đề xuất:** Đội ngũ Kỹ thuật THL
- **Ngày tạo:** 2026-12-09
- **Phân hệ liên quan:** `core`, `etax`, `bank`, `amis`, `audit`, `cflow`, `portal`

---

## 1. Tóm tắt đề xuất
Chuyển mô hình hệ thống sang **Website là kênh chính (Web-First SaaS)** kết hợp **Modular Monolith** (`.NET 10` + `Angular 20`) và **Lưu trữ lai 4 tầng** để mở rộng nhiều phân hệ kế toán mà không làm phình Server.

## 2. Phương án kỹ thuật chính
1. **Đa phân hệ độc lập:** Tách Backend theo từng module (`Server/Modules/<TenPhanHe>`) gắn với Schema PostgreSQL riêng (`core.*`, `etax.*`, `bank.*`...) và Lazy-load trên Angular 20.
2. **Lưu trữ không phình Server:** Server chỉ chạy `TaxSyncWorker` đồng bộ Thuế vào RAM rồi đẩy thẳng gói nén `.json.gz` và file gốc `.xml/.pdf` sang **Google Drive công ty khách hàng** (kèm vùng đệm tạm tối đa 7 ngày), trên Server chỉ lưu mục lục `SyncManifest`.
3. **Tốc độ 0ms tại trình duyệt:** Chạy PostgreSQL WebAssembly (`PGlite` trên `OPFS`) ngay trong trình duyệt kết hợp lưu file thật ra `C:\Users\<User>\Documents\TroLyKeToan_THL\` (`startIn: 'documents'`).
4. **Tự động nâng cấp kiến trúc & CI/CD:** Đồng bộ phiên bản bảng/giao diện tự động qua `SignalR` + HTTP Header; kiểm thử kiến trúc và triển khai tự động qua GitHub Actions.

> **Chi tiết đặc tả đầy đủ:** Xem tại [Kiến trúc v2.0 — Website Kế toán Đa Phân hệ & Lưu trữ Lai THL](../phien-ban/v2.0-kien-truc-phan-he-hop-nhat.md).
