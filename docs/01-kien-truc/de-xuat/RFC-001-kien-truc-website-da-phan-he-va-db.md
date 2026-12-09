# RFC-001: Chuyển đổi sang Kiến trúc Website Đa Phân hệ & Lưu trữ Lai THL

- **Trạng thái:** Đã phê duyệt — Đã hợp nhất vào [Kiến trúc v2.0](../phien-ban/v2.0-kien-truc-phan-he-hop-nhat.md)
- **Người đề xuất:** Đội ngũ Kỹ thuật THL
- **Ngày tạo:** 2026-12-09
- **Phân hệ liên quan:** `core`, `etax`, `bank`, `amis`, `audit`, `cflow`, `portal`

---

## 1. Tóm tắt đề xuất
Chuyển hệ thống sang mô hình **Website SaaS (Web-First)** dùng `Angular 20` + `.NET 10 Modular Monolith`, cho phép phát triển nối tiếp nhiều phân hệ kế toán độc lập và đẩy phần dữ liệu nặng về máy khách (`PGlite/OPFS` + `Documents`) và `Google Drive` của doanh nghiệp.

## 2. Phương án đã chọn
| Hạng mục | Giải pháp chốt |
| :--- | :--- |
| **Cấu trúc mã nguồn** | `Modular Monolith` (`.NET 10`) + `Lazy-load` (`Angular 20`), chia schema PostgreSQL riêng theo từng phân hệ. |
| **Lưu trữ dữ liệu** | Server giữ mục lục `SyncManifest` nhẹ; file gốc & dữ liệu ngày đẩy sang `Google Drive` khách; trình duyệt chạy `PGlite` trên `OPFS` + lưu bản sao ra `Documents`. |
| **Cập nhật máy khách** | Tự động nâng cấp bảng `PGlite` và giao diện qua `SignalR` + `HTTP Version Headers`. |
| **Phân hệ khởi đầu** | Chuẩn hóa phân hệ `etax` ([1-hoa-don-dien-tu](../../02-tinh-nang/1-hoa-don-dien-tu/README.md)) làm mẫu cho các phân hệ sau. |

👉 **Xem bản kiến trúc đầy đủ tại:** [Kiến trúc v2.0 — Hệ thống Website Kế toán Đa Phân hệ THL](../phien-ban/v2.0-kien-truc-phan-he-hop-nhat.md)
