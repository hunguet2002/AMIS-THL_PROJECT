# 04. Tích hợp Hệ thống Ngoại vi

Thư mục này quản lý **hợp đồng dữ liệu (Data Contracts)** giữa hệ sinh thái Trợ lý Kế toán và 3 nhóm nền tảng bên ngoài. Mỗi khi đối tác ngoài thay đổi phiên bản biểu mẫu hoặc giao thức kết nối, tài liệu tương ứng tại đây phải được cập nhật ngày kiểm chứng mới nhất.

---

## Danh mục đầu mối tích hợp

| Đầu mối tích hợp | Phân hệ đảm nhiệm | Tài liệu chi tiết | Trạng thái kiểm chứng |
| :--- | :--- | :--- | :--- |
| **1. Phần mềm Kế toán MISA AMIS** | `amis` (`FTR-004`) | [misa-amis.md](misa-amis.md) | Đã có mẫu 9 tệp Excel ban đầu; cần kiểm chứng mở rộng cho TT133 & Open API. |
| **2. Cổng Tổng cục Thuế (HĐĐT & Thuế điện tử)** | `etax` (`FTR-002`, `FTR-003`) | [cong-thue-gdt.md](cong-thue-gdt.md) | Đang vận hành luồng HĐĐT trên Desktop WPF; đang quy hoạch luồng Tờ khai thuế. |
| **3. Ngân hàng điện tử (eBanking Sao kê)** | `bank` (`FTR-001`) | [ngan-hang-ebanking.md](ngan-hang-ebanking.md) | Đã đối chứng mẫu MBBank, VPBank; đang khảo sát mở rộng các ngân hàng lớn khác. |

---

## Nguyên tắc chung khi tích hợp ngoại vi
1. **Không lưu cứng thông tin đăng nhập trong mã nguồn hoặc tài liệu Git:** Mọi tài khoản cổng thuế, token kết nối MISA phải được mã hóa tại máy trạm hoặc biến môi trường bảo mật.
2. **Quản lý phiên bản biểu mẫu (Template Versioning):** Các tệp Excel xuất/nhập hoặc cấu trúc XML (như chuẩn XML HĐĐT theo Quyết định 1450/QĐ-TCT, tờ khai HTKK) phải ghi rõ phiên bản áp dụng.
3. **Cơ chế chống trùng & Idempotency:** Mọi tiến trình đồng bộ nhiều lần cùng một kỳ dữ liệu phải cho ra kết quả duy nhất, không tạo bản ghi trùng trong PostgreSQL.
