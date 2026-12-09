# Cổng giao tiếp Khách hàng và Trợ lý AI

- **Mã tính năng:** `FTR-007`
- **Phân hệ / DB Schema:** `portal`
- **Nền tảng triển khai:** Web Portal
- **Trạng thái nghiệp vụ:** `Dự thảo` — Kế thừa từ [SDR v2.5.0 — Mục 4.4](../../99-lich-su/sdr-v2.5.0.md), cần chốt ranh giới bảo mật dữ liệu giữa các khách hàng.

---

## 1. Mục tiêu & Bài toán nghiệp vụ
Giúp giám đốc doanh nghiệp khách hàng và kế toán nội bộ tra cứu nhanh các chỉ số tài chính thiết yếu (Doanh thu - Chi phí tạm tính, Thuế dự kiến phải nộp, Công nợ phải thu/phải trả, Tồn kho) và hỏi đáp số liệu tự nhiên bằng tiếng Việt qua Trợ lý AI mà không phải chờ kế toán viên xuất file thủ công từng lần.

## 2. Phạm vi chức năng chính
1. **Bảng tin Tài chính định kỳ cho Khách hàng:**
   - Tổng hợp nhanh Doanh thu - Chi phí - Lợi nhuận ước tính, tình hình nghĩa vụ thuế (GTGT, TNDN, TNCN), tuổi nợ phải thu/phải trả và danh mục chứng từ khách hàng còn nợ kế toán (liên kết từ `FTR-005`).
2. **Tra cứu Công nợ & Tồn kho trực tuyến:**
   - Lọc theo kỳ, đối tác, mặt hàng dựa trên dữ liệu đã được kế toán phụ trách xác nhận chốt kỳ.
3. **Trợ lý AI hỏi đáp số liệu kế toán:**
   - Phân tích câu hỏi tiếng Việt (Intent + Entity) để truy vấn đúng dữ liệu trong phạm vi doanh nghiệp được phân quyền (Row-Level Security theo `company_id`), tuyệt đối không rò rỉ dữ liệu chéo giữa các công ty khách hàng.

## 3. Cấu trúc bảng dữ liệu dự kiến (`portal.*`)
- `portal.client_accounts`: Tài khoản đăng nhập dành riêng cho đại diện doanh nghiệp khách hàng, khóa chặt với `company_id`.
- `portal.published_periods`: Chỉ những kỳ kế toán đã được kế toán phụ trách bấm **"Công bố cho khách hàng"** mới hiển thị lên cổng tra cứu (tránh khách hàng xem nhầm số liệu đang hạch toán dở dang).
- `portal.chat_sessions` & `portal.chat_messages`: Lịch sử truy vấn Trợ lý AI để kiểm soát độ chính xác câu trả lời.

## 4. Cần chốt thêm với Kế toán
- [ ] Top 3–5 báo cáo tóm tắt mà chủ doanh nghiệp khách hàng quan tâm nhất hàng tháng (tổng hợp từ Phần 5 Bảng khảo sát kế toán).
- [ ] Quy trình duyệt trước khi mở số liệu cho khách hàng xem (chỉ hiển thị số đã chốt kỳ hay hiển thị cả số tạm tính?).
