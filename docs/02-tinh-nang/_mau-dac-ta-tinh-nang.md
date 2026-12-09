# [Tên Tính năng]

- **Mã tính năng:** `FTR-xxx`
- **Phân hệ / DB Schema:** `core` | `etax` | `bank` | `amis` | `audit` | `cflow` | `portal`
- **Nền tảng triển khai:** Desktop WPF | Web Portal | Background Worker
- **Trạng thái nghiệp vụ:** `Dự thảo` | `Đang khảo sát` | `Đã xác nhận` | `Đang vận hành`
- **Người xác nhận nghiệp vụ:** *(Ghi tên/vai trò và ngày duyệt khi được chốt)*

---

## 1. Mục tiêu & Bài toán nghiệp vụ
Mô tả ngắn gọn vấn đề thực tế của kế toán viên / khách hàng mà tính năng này giải quyết.

## 2. Đầu vào & Đầu ra

| Chiều dữ liệu | Nguồn / Đích | Định dạng | Ghi chú |
| :--- | :--- | :--- | :--- |
| **Đầu vào** | ... | ... | ... |
| **Đầu ra** | ... | ... | ... |

## 3. Quy tắc xử lý & Định khoản liên quan
- Liệt kê các quy tắc nghiệp vụ riêng của tính năng.
- Dẫn chiếu tới [Nghiệp vụ kế toán dùng chung](../03-nghiep-vu-ke-toan/README.md) nếu quy tắc áp dụng cho nhiều phân hệ.

## 4. Tình huống ngoại lệ (Edge Cases)
- Dữ liệu trùng lặp, thiếu thông tin, mất kết nối cổng ngoài, sai lệch số tiền... và cách hệ thống cảnh báo / chặn lỗi.

## 5. Cấu trúc bảng dữ liệu dự kiến (`<schema>.*`)
- `<schema>.<ten_bang>`: Mô tả vai trò chính của bảng.

## 6. Danh mục cần chốt với Kế toán (Open Questions)
- [ ] Câu hỏi 1...
- [ ] Câu hỏi 2...

## 7. Tiêu chí nghiệm thu (Acceptance Criteria)
- [ ] Tiêu chí 1...
- [ ] Tiêu chí 2...
