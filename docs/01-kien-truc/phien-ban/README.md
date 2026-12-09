# Lịch sử các Phiên bản Kiến trúc

Thư mục này lưu giữ bức tranh kiến trúc của hệ thống qua từng giai đoạn phát triển lớn để đội ngũ kỹ thuật và quản lý dễ dàng đối chiếu, bảo trì hoặc nâng cấp.

| Phiên bản | Trạng thái | Tóm tắt trọng tâm | Tài liệu chi tiết |
| :--- | :--- | :--- | :--- |
| **`v1.0`** | Đang vận hành cục bộ / Chuyển giao | Web Portal xử lý sao kê & xuất Excel AMIS độc lập; App Desktop WPF (`FdiEInvoiceSuite`) lưu JSON/Postgres schema `fdi` riêng lẻ. | [v1.0-nen-tang-ban-dau.md](v1.0-nen-tang-ban-dau.md) |
| **`v2.0`** | Đang quy hoạch & Tái cấu trúc | Hợp nhất mô hình **Modular Architecture**, loại bỏ định danh `fdi`, phân tách PostgreSQL Multi-Schema (`core`, `etax`, `bank`, `amis`, `audit`, `cflow`, `portal`). | [v2.0-kien-truc-phan-he-hop-nhat.md](v2.0-kien-truc-phan-he-hop-nhat.md) |
