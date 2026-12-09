# ADR-001: Chuẩn hóa mã phân hệ theo nghiệp vụ và Database Schema thay thế `fdi`

- **Ngày:** 2026-12-09
- **Trạng thái:** Chấp thuận
- **Liên kết đề xuất:** [RFC-001](../de-xuat/RFC-001-kien-truc-website-da-phan-he-va-db.md)

## 1. Bối cảnh
Hệ thống đang mở rộng từ các công cụ riêng lẻ (ứng dụng WPF lấy hóa đơn mang tên `fdi` và ứng dụng Web đối soát sao kê) thành một nền tảng Trợ lý Kế toán toàn diện gồm nhiều phân hệ. Cần một quy tắc đặt tên thống nhất từ tài liệu đến mã nguồn và PostgreSQL để dễ quản lý và mở rộng về sau.

## 2. Quyết định
1. **Ngừng sử dụng tiền tố/schema `fdi`** cho các phân hệ và bảng dữ liệu mới; lên lộ trình chuyển đổi toàn bộ schema `fdi` hiện hữu sang schema nghiệp vụ chuẩn.
2. **Áp dụng mã phân hệ ngắn gọn theo miền nghiệp vụ (3–6 ký tự)** làm tên PostgreSQL Schema và tên Module trong mã nguồn:
   - `core`: Dữ liệu lõi & doanh nghiệp dùng chung.
   - `etax`: Hóa đơn điện tử, Tờ khai thuế & Thông báo thuế từ cổng Tổng cục Thuế.
   - `bank`: Sao kê ngân hàng & Đối soát số dư.
   - `amis`: Xuất/Nhập và Đối chiếu dữ liệu MISA AMIS.
   - `audit`: Kiểm soát rủi ro thuế & Hồ sơ chứng từ.
   - `cflow`: Kế hoạch dòng tiền & Tự động hóa hợp đồng.
   - `portal`: Cổng giao tiếp khách hàng & Trợ lý AI.
3. Chi tiết bảng ánh xạ và quy tắc đặt tên bảng tuân thủ theo [Quy ước Phân hệ & DB Schema](../quy-uoc-phan-he-va-db.md).

## 3. Lý do
- Tách biệt rõ phạm vi trách nhiệm của từng phân hệ, tránh xung đột tên bảng khi dự án lớn dần.
- Bất kỳ thành viên nào nhìn vào tên bảng (`etax.tax_declarations`, `bank.statements`) hoặc tên nhánh/commit (`feat(etax): ...`) đều nhận biết ngay phân hệ liên quan.

## 4. Hệ quả
- **Tích cực:** Dễ dàng bổ sung phân hệ mới theo đúng khuôn mẫu mà không ảnh hưởng các phân hệ cũ; đồng bộ giữa WPF, Web Backend và kho tài liệu.
- **Cần lưu ý:** Cần thực hiện bước migration dữ liệu an toàn từ `fdi.*` sang `core.*` và `etax.*` trên PostgreSQL trước khi gỡ bỏ cấu hình cũ.
