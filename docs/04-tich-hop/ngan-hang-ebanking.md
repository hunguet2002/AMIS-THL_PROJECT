# Tích hợp Sao kê Ngân hàng Điện tử (eBanking)

- **Phân hệ phụ trách:** `bank` ([FTR-001](../02-tinh-nang/ngan-hang-doi-soat/README.md))

---

## 1. Ma trận định dạng Sao kê theo Ngân hàng

Mỗi ngân hàng xuất tệp Excel/CSV với vị trí dòng tiêu đề, cách tách cột Thu/Chi và định dạng số/ngày tháng khác nhau. Bảng dưới đây theo dõi trạng thái hỗ trợ từng ngân hàng:

| Ngân hàng | Mã ngắn | Định dạng đầu vào | Đặc điểm kỹ thuật cần lưu ý | Trạng thái hỗ trợ |
| :--- | :---: | :--- | :--- | :--- |
| **MBBank** | `MB` | `.xlsx` | Cột Ghi nợ / Ghi có tách riêng, có số dư sau giao dịch. | Đã có mẫu đối chứng (cần chuẩn hóa test ẩn danh) |
| **VPBank** | `VPB` | `.xlsx` | Phí giao dịch thẻ quốc tế thường tách dòng đi kèm giao dịch gốc. | Đã có mẫu đối chứng (cần chuẩn hóa test ẩn danh) |
| **Vietcombank** | `VCB` | `.xlsx`, `.csv` | Dòng thông tin tài khoản ở phần đầu khá dài; chú ý dấu phân cách hàng nghìn `.` / `,`. | Chờ bổ sung mẫu ẩn danh từ kế toán |
| **Techcombank** | `TCB` | `.xlsx` | Có thể gộp cột số tiền kèm dấu `+/-` hoặc tách cột tùy kênh eBanking doanh nghiệp (F@st EBank / TCB Business). | Chờ bổ sung mẫu ẩn danh từ kế toán |
| **BIDV** | `BIDV` | `.xlsx` | Chú ý định dạng cột Ngày hiệu lực vs Ngày giao dịch. | Chờ bổ sung mẫu ẩn danh từ kế toán |
| **ACB / VietinBank** | `ACB`, `CTG` | `.xlsx` | Nhiều doanh nghiệp vừa và nhỏ sử dụng. | Chờ bổ sung mẫu ẩn danh từ kế toán |

---

## 2. Quy chuẩn Bộ mẫu Kiểm thử Ẩn danh (Anonymized Fixtures)

Khi kế toán cung cấp mẫu sao kê ngân hàng mới để đội kỹ thuật hỗ trợ thêm:
1. Giữ nguyên **100% cấu trúc dòng tiêu đề, kiểu dữ liệu ô (Date/Number/Text) và công thức Excel** của tệp gốc ngân hàng xuất ra.
2. Thay toàn bộ tên công ty thật, số tài khoản thật, họ tên cá nhân trong cột diễn giải bằng dữ liệu giả lập (`CONG TY TNHH MAU A`, `0109999999`) trước khi đưa vào bộ kiểm thử tự động.
