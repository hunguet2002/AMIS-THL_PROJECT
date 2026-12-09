# Tích hợp Cổng Tổng cục Thuế (HĐĐT & Thuế điện tử)

- **Phân hệ phụ trách:** `etax` ([FTR-002](../02-tinh-nang/hoa-don-dien-tu/README.md), [FTR-003](../02-tinh-nang/to-khai-thue/README.md))
- **Ứng dụng thực thi chính:** Desktop Suite (`WPF .NET 8`)

---

## 1. Hai đầu mối cổng thuế

| Đầu mối | Cổng giao tiếp | Dữ liệu thu thập chính | Định dạng gốc |
| :--- | :--- | :--- | :--- |
| **Cổng Hóa đơn điện tử** | `hoadondientu.gdt.gov.vn` | Hóa đơn mua vào, Hóa đơn bán ra (có mã CQT, không mã, máy tính tiền), chi tiết dòng hàng, trạng thái hóa đơn. | JSON tra cứu, `.xml` (hồ sơ gốc), `.pdf` / `.html` (bản thể hiện). |
| **Cổng Thuế điện tử (eTax)** | `thuedientu.gdt.gov.vn` | Tờ khai thuế đã nộp, Thông báo tiếp nhận/chấp nhận của CQT, Giấy nộp tiền NSNN, Tra cứu nghĩa vụ thuế. | `.xml` chuẩn HTKK, `.pdf` thông báo. |

---

## 2. Yêu cầu kỹ thuật & Xử lý lỗi khi đồng bộ

1. **Quản lý phiên đăng nhập & Captcha:**
   - Hạn chế đăng nhập lại liên tục bằng cách tái sử dụng phiên hợp lệ (Bearer Token / Session) trong thời hạn cho phép.
   - Hỗ trợ cơ chế xử lý SVG/Image Captcha ổn định và cho phép người dùng nhập tay dự phòng khi cổng thuế đổi mẫu Captcha đột xuất.
2. **Chia nhỏ khoảng thời gian truy vấn (Chunking & Throttling):**
   - Cổng thuế giới hạn khoảng ngày mỗi lần tra cứu (thường tối đa 30 ngày/lần) và có giới hạn tần suất gọi (Rate Limit).
   - Tiến trình đồng bộ phải tự động cắt kỳ dài (Quý / Năm) thành từng chặng ngắn, có độ trễ an toàn và cơ chế chạy tiếp từ điểm dừng (`Checkpoint`) nếu mạng gián đoạn.
3. **Bảo toàn chứng từ gốc:**
   - Mọi tệp `.xml` tải về phải giữ nguyên vẹn chữ ký số gốc của người bán / cơ quan thuế (tuyệt đối không format lại làm hỏng chữ ký số XML).
