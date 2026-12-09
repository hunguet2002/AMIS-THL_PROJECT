# Bộ Tiêu chí Kiểm soát "Số đúng & Số phù hợp" (`CHK-xxx`)

Tài liệu này quy định các chốt chặn kiểm tra tự động cho phân hệ [`FTR-005` — Kiểm soát rủi ro](../02-tinh-nang/kiem-soat-rui-ro/README.md), chia làm 3 tầng kiểm soát.

---

## Tầng 1: Kiểm soát "Số đúng" (Toán học & Đối chiếu chéo)

| Mã | Tên tiêu chí kiểm tra | Công thức / Điều kiện đạt | Hành động khi vi phạm | Trạng thái |
| :--- | :--- | :--- | :--- | :--- |
| **`CHK-001`** | Cân bằng số dư từng tài khoản ngân hàng | `Dư đầu + Tổng Thu - Tổng Chi = Dư cuối sao kê` (`Diff = 0 đ`) | **Chặn cứng** không cho xuất tệp chứng từ ngân hàng. | Chờ xác nhận chính thức |
| **`CHK-002`** | Không âm quỹ tiền mặt tại mọi thời điểm | Tồn quỹ `TK 111` cuối mỗi ngày $\ge 0\text{ đ}$ | Cảnh báo **Nghiêm trọng**, chỉ rõ ngày bắt đầu âm quỹ. | Chờ xác nhận |
| **`CHK-003`** | Khớp thuế GTGT đầu vào giữa Bảng kê HĐĐT và Sổ cái / Tờ khai | Tổng thuế đủ điều kiện khấu trừ trên bảng kê khớp phát sinh Nợ `TK 133` và chỉ tiêu tờ khai `01/GTGT` | Cảnh báo **Nghiêm trọng**, liệt kê danh sách số hóa đơn lệch. | Chờ xác nhận |
| **`CHK-004`** | Khớp doanh thu & thuế đầu ra giữa HĐĐT bán ra và Sổ cái | Tổng tiền chưa thuế & thuế trên HĐĐT bán ra khớp Có `TK 511` / Có `TK 33311` | Cảnh báo **Nghiêm trọng**, liệt kê hóa đơn chưa hạch toán hoặc hạch toán lệch. | Chờ xác nhận |

---

## Tầng 2: Kiểm soát "Số phù hợp" (Rủi ro Thuế & Tài chính)

| Mã | Chỉ tiêu rủi ro | Dấu hiệu nhận diện | Ngưỡng tham chiếu | Trạng thái |
| :--- | :--- | :--- | :--- | :--- |
| **`CHK-101`** | Tồn quỹ tiền mặt lớn bất hợp lý | Dư Nợ `TK 111` lớn kéo dài, đặc biệt khi đang có dư vay `TK 341` và chi phí lãi vay `TK 635` | Cấu hình theo quy mô doanh thu từng công ty | Đang khảo sát ngưỡng |
| **`CHK-102`** | Tỷ lệ Giá vốn / Doanh thu bất thường | `TK 632 / TK 511` vượt ngưỡng trung bình ngành hoặc biến động đột biến giữa các tháng | Phân tách theo 4 ngành: Thương mại, Dịch vụ, Sản xuất, Xây lắp | Đang khảo sát ngưỡng |
| **`CHK-103`** | Hóa đơn mua vào từ NCC rủi ro thuế | MST người bán ở trạng thái ngừng hoạt động, tạm nghỉ kinh doanh hoặc thuộc danh sách cảnh báo CQT | Kiểm tra tức thì trạng thái MST khi đồng bộ `etax` | Chờ xác nhận nguồn tra cứu |
| **`CHK-104`** | Công nợ treo quá hạn lâu ngày | Số dư chi tiết `131`, `331`, `141` không có giao dịch thanh toán/quyết toán quá $N$ tháng | Gợi ý: 6 tháng / 12 tháng | Đang khảo sát ngưỡng |

---

## Tầng 3: Kiểm soát Hồ sơ Chứng từ còn thiếu

| Mã | Tình huống thiếu hồ sơ | Hồ sơ cần yêu cầu khách hàng bổ sung | Trạng thái |
| :--- | :--- | :--- | :--- |
| **`CHK-201`** | Có lệnh chi chuyển khoản cho NCC/đối tác nhưng chưa có hóa đơn đầu vào | Hóa đơn GTGT hợp lệ hoặc Hợp đồng / Biên bản thanh lý / Đề nghị hoàn ứng | Chờ xác nhận |
| **`CHK-202`** | Hóa đơn mua vào đạt ngưỡng bắt buộc thanh toán không dùng tiền mặt nhưng chưa thấy ủy nhiệm chi | Chứng từ thanh toán qua ngân hàng hoặc Hợp đồng ghi nhận trả chậm | Chờ cập nhật ngưỡng theo Luật Thuế GTGT hiện hành |
| **`CHK-203`** | Chi phí lương, công tác phí, tiếp khách hạch toán trong kỳ | Bảng chấm công, bảng lương ký nhận, quyết định công tác, bảng kê chi tiết | Chờ xác nhận theo loại hình DN |
