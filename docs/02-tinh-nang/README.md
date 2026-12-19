# 02. Danh mục Tính năng theo Phân hệ

Thư mục này tập trung vào các phân hệ đang triển khai thực tế. Khi mở rộng thêm phân hệ mới, tạo thư mục theo số thứ tự từ mẫu [_mau-dac-ta-tinh-nang.md](_mau-dac-ta-tinh-nang.md).

---

## Tính năng đang triển khai

| Thứ tự | Mã | Tên Tính năng / Phân hệ | Schema (`DB`) | Tài liệu | Trạng thái |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **0** | `FTR-000` | Đăng nhập Google & Phân quyền Công ty | `core` | [0-dang-nhap-google-va-phan-quyen](0-dang-nhap-google-va-phan-quyen/README.md) | Đã có Google OAuth và phân quyền theo tổ chức, MST, nghiệp vụ. Cần nghiệm thu bằng tài khoản thật. |
| **1** | `FTR-002` | Hóa đơn điện tử & Bảng kê mua/bán | `etax` | [1-hoa-don-dien-tu](1-hoa-don-dien-tu/README.md) | **Đang triển khai (Tính năng số 1)** |
| **2** | `FTR-003` | Tờ khai thuế, thông báo & giấy nộp tiền | `etax` | [2-to-khai-thue](2-to-khai-thue/README.md) | **Đang triển khai kỹ thuật** |
| **3** | `FTR-001` | Sao kê ngân hàng & Lưu trữ Kho Drive (Bước 2) | `bank` | [3-sao-ke-ngan-hang](3-sao-ke-ngan-hang/README.md) | **Đang triển khai kỹ thuật (Tải, nhận diện ngân hàng & lưu Drive chuẩn Bước 2)** |

---

## Các phân hệ quy hoạch tiếp theo *(Chưa sử dụng)*

| Mã | Tên Tính năng / Phân hệ | Schema (`DB`) | Trạng thái |
| :--- | :--- | :--- | :--- |
| `FTR-004` | Xuất chứng từ & Đối chiếu MISA AMIS | `amis` | Chưa sử dụng |
| `FTR-005` | Kiểm soát rủi ro số liệu | `audit` | Chưa sử dụng |
| `FTR-006` | Kế hoạch dòng tiền & Hợp đồng | `cflow` | Chưa sử dụng |
| `FTR-007` | Cổng khách hàng & Trợ lý AI | `portal` | Chưa sử dụng |
