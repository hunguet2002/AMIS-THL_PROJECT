# ADR-002: Quản lý tài liệu sống (Docs-as-Code) và quy tắc xác nhận nghiệp vụ kế toán

- **Ngày:** 2026-12-09
- **Trạng thái:** Chấp thuận

## 1. Bối cảnh
Yêu cầu nghiệp vụ kế toán thực tế không có sẵn trọn vẹn ngay từ đầu mà được thu thập dần từ các đợt khảo sát kế toán viên, biên bản họp và các tình huống phát sinh hàng tháng ở nhiều doanh nghiệp khách hàng. Ngoài ra, repo tài liệu `AMIS-THL_PROJECT` đang để ở chế độ công khai (Public).

## 2. Quyết định
1. **Tách tài liệu lịch sử khỏi đặc tả sống:** Bản [SDR v2.5.0](../../99-lich-su/sdr-v2.5.0.md) được giữ nguyên vẹn trong `99-lich-su/` để tra cứu. Mọi tính năng triển khai mới hoặc chuẩn hóa lại phải được quản lý theo mã `FTR-xxx` trong [`02-tinh-nang/`](../../02-tinh-nang/README.md).
2. **Gắn trạng thái xác nhận rõ ràng cho mọi quy tắc kế toán:**
   - `Dự thảo / Chờ xác nhận`: Ý kiến mới thu thập từ khảo sát hoặc đề xuất kỹ thuật, chưa dùng làm căn cứ nghiệm thu tự động.
   - `Đã xác nhận`: Đã được Kế toán trưởng / Người phụ trách nghiệp vụ duyệt, ghi rõ ngày hiệu lực và phạm vi áp dụng (TT133 / TT200 / đặc thù doanh nghiệp).
3. **Bảo mật dữ liệu trên Repo công khai:** Tuyệt đối không đưa chứng từ gốc của khách hàng, mật khẩu cổng thuế/MISA, hoặc danh sách thông tin nhạy cảm chưa ẩn danh lên Git.

## 3. Lý do
- Giúp đội kỹ thuật code đúng quy tắc đã được duyệt, tránh sửa đi sửa lại do hiểu nhầm giữa "ý kiến cá nhân một kế toán viên" và "quy tắc chuẩn toàn công ty".
- Cho phép tài liệu lớn dần một cách ngăn nắp theo từng đợt tổng hợp từ phòng Kế toán.

## 4. Hệ quả
- **Tích cực:** Kiểm soát chặt chẽ chất lượng nghiệp vụ ("Số đúng & Số phù hợp") và an toàn thông tin khách hàng.
- **Cần lưu ý:** Mỗi PR cập nhật quy tắc trong `02-tinh-nang/` hoặc `03-nghiep-vu-ke-toan/` cần dẫn chiếu tới Issue hoặc biên bản xác nhận tương ứng.
