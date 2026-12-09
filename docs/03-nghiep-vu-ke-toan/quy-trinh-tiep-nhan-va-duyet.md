# Quy trình Tiếp nhận và Xác nhận Nghiệp vụ từ Kế toán

Đặc thù của dự án kế toán là yêu cầu nghiệp vụ phát sinh liên tục từ thực tế xử lý hồ sơ hàng tháng (mẫu sao kê mới, thông tư thuế thay đổi, đặc thù hạch toán theo ngành Thương mại / Dịch vụ / Sản xuất / Xây lắp). Quy trình 4 bước dưới đây giúp tài liệu được **tổng hợp từ từ nhưng không bị rối hoặc mâu thuẫn**.

---

## Sơ đồ luồng chuẩn hóa tri thức kế toán

```mermaid
flowchart LR
    A["1. Tiếp nhận thô<br/>(Khảo sát / Họp / Issue)"] --> B["2. Bóc tách & Ẩn danh<br/>(Gán mã RULE / CHK dự thảo)"]
    B --> C["3. Xác nhận nghiệp vụ<br/>(Kế toán trưởng duyệt)"]
    C --> D["4. Triển khai & Kiểm thử<br/>(Liên kết FTR-xxx & PR Code)"]
```

---

## Chi tiết 4 bước thực hiện

### Bước 1: Tiếp nhận đầu vào từ Kế toán
Mọi ý kiến, khó khăn, mẫu biểu từ kế toán viên được ghi nhận qua một trong hai kênh:
1. **Đợt khảo sát / Biên bản họp định kỳ:** Ghi nhận đợt thu thập vào [`khao-sat-nhu-cau/README.md`](khao-sat-nhu-cau/README.md) (tệp Excel/chứng từ gốc chứa tên khách hàng lưu ở Drive nội bộ, chỉ trích xuất thống kê và yêu cầu tổng hợp lên Git).
2. **Tình huống phát sinh hàng ngày:** Tạo GitHub Issue theo mẫu [Yêu cầu nghiệp vụ kế toán](../../.github/ISSUE_TEMPLATE/yeu-cau-nghiep-vu.md).

### Bước 2: Phân loại và Đưa vào trạng thái `Dự thảo`
Kỹ thuật phối hợp với người đề xuất phân loại quy tắc vào đúng nơi:
- Nếu là **quy tắc định khoản / đánh số chứng từ dùng chung**: Thêm dòng mới vào [danh-muc-quy-tac-hach-toan.md](danh-muc-quy-tac-hach-toan.md) với mã `RULE-xxx`, trạng thái `Chờ duyệt`.
- Nếu là **quy tắc cảnh báo rủi ro / thiếu chứng từ**: Thêm vào [bo-tieu-chi-kiem-soat-so-lieu.md](bo-tieu-chi-kiem-soat-so-lieu.md) với mã `CHK-xxx`, trạng thái `Chờ duyệt`.
- Nếu là **yêu cầu riêng của một màn hình/tính năng**: Đưa vào mục *Cần chốt thêm với Kế toán* của tệp `FTR-xxx` tương ứng trong [`02-tinh-nang/`](../02-tinh-nang/README.md).

### Bước 3: Xác nhận bởi Người phụ trách nghiệp vụ
Một quy tắc chỉ được chuyển sang trạng thái **`Đã xác nhận`** khi chốt rõ 4 thông tin:
1. **Phạm vi chế độ kế toán:** Áp dụng cho `TT133`, `TT200`, hay cả hai?
2. **Phạm vi doanh nghiệp:** Quy tắc chuẩn toàn hệ thống hay cấu hình riêng theo từng khách hàng (`company_id`)?
3. **Ngoại lệ cần duyệt tay:** Trường hợp nào máy không được tự quyết mà phải gắn cờ cho kế toán viên kiểm tra?
4. **Người duyệt & Ngày hiệu lực:** Ai xác nhận và áp dụng từ kỳ kế toán nào?

### Bước 4: Liên kết sang Mã nguồn & Bộ kiểm thử
Khi lập trình trên repo mã nguồn, Pull Request và Unit Test phải trích dẫn đúng mã `FTR-xxx` và `RULE-xxx` / `CHK-xxx` để đảm bảo mỗi dòng code nghiệp vụ đều truy ngược được nguồn gốc kế toán đã duyệt.
