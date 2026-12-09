# 02. Danh mục Tính năng theo Phân hệ

Mỗi tính năng hoặc cụm tính năng được định danh bằng mã **`FTR-xxx`**, ánh xạ trực tiếp tới **Mã phân hệ / DB Schema** trong [Quy ước Phân hệ & DB Schema](../01-kien-truc/quy-uoc-phan-he-va-db.md).

- **Thêm tính năng mới:** Sao chép từ [_mau-dac-ta-tinh-nang.md](_mau-dac-ta-tinh-nang.md). Bắt đầu từ một tệp `README.md` trong thư mục phân hệ và tách nhỏ thêm tệp khi nghiệp vụ mở rộng.
- **Nguyên tắc xác nhận:** Các mô tả kế thừa từ [SDR v2.5.0](../99-lich-su/sdr-v2.5.0.md) chỉ được nâng lên trạng thái `Đã xác nhận` sau khi người phụ trách nghiệp vụ kế toán duyệt quy tắc và tiêu chí nghiệm thu.

---

## Bản đồ Phân hệ & Tính năng

| Mã | Tên Tính năng / Phân hệ | Schema (`DB`) | Nền tảng chính | Tài liệu | Trạng thái nghiệp vụ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`FTR-001`** | Ngân hàng & Đối soát dòng tiền | `bank` | Web Portal | [Xem](ngan-hang-doi-soat/README.md) | Dự thảo — Chờ kế toán xác nhận mở rộng đa ngân hàng |
| **`FTR-002`** | Hóa đơn điện tử & Bảng kê mua/bán | `etax` | Desktop WPF + Web | [Xem](hoa-don-dien-tu/README.md) | Dự thảo — Chờ chốt quy tắc HĐ điều chỉnh/thay thế |
| **`FTR-003`** | Tờ khai thuế & Thông báo thuế | `etax` | Desktop WPF + Web | [Xem](to-khai-thue/README.md) | Dự thảo — Quy hoạch mới (mở rộng từ phân hệ `etax`) |
| **`FTR-004`** | Xuất chứng từ & Đối chiếu MISA AMIS | `amis` | Web Portal + Worker | [Xem](dong-bo-bao-cao-amis/README.md) | Dự thảo — Cần xác nhận mẫu theo TT133 & TT200 |
| **`FTR-005`** | Kiểm soát rủi ro ("Số đúng & Số phù hợp") | `audit` | Web Portal + Worker | [Xem](kiem-soat-rui-ro/README.md) | Đang thu thập từ khảo sát kế toán |
| **`FTR-006`** | Kế hoạch dòng tiền & Tự động hóa hợp đồng | `cflow` | Web Portal | [Xem](ke-hoach-dong-tien-hop-dong/README.md) | Dự thảo — Cần chốt mẫu pháp lý chuẩn |
| **`FTR-007`** | Cổng giao tiếp khách hàng & Trợ lý AI | `portal` | Web Portal | [Xem](cong-khach-hang-ai/README.md) | Dự thảo — Cần chốt phạm vi phân quyền khách hàng |
