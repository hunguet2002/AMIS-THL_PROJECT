# Xuất chứng từ và Đồng bộ Báo cáo MISA AMIS

- **Mã tính năng:** `FTR-004`
- **Phân hệ / DB Schema:** `amis`
- **Nền tảng triển khai:** Web Portal + Sync Worker
- **Trạng thái nghiệp vụ:** `Dự thảo` — Cần xác nhận chuẩn cột Import MISA cho cả chế độ TT133 và TT200.
- **Tài liệu tham khảo lịch sử:** [SDR v2.5.0 — Mục VI](../../99-lich-su/sdr-v2.5.0.md)

---

## 1. Mục tiêu & Bài toán nghiệp vụ
Chuyển hóa dữ liệu đã được làm sạch và đối soát từ phân hệ Ngân hàng (`bank`) và Thuế/Hóa đơn (`etax`) thành bộ chứng từ hạch toán chuẩn đẩy lên MISA AMIS (qua tệp Excel Import chuẩn hoặc kết nối đồng bộ), đồng thời lấy ngược hệ thống báo cáo/danh mục từ MISA AMIS về để đối chiếu hai chiều.

## 2. Hai chiều dữ liệu của phân hệ `amis`

| Chiều | Nghiệp vụ chi tiết | Phương thức kỹ thuật |
| :--- | :--- | :--- |
| **Chiều Đẩy lên MISA (Outbound)** | Sinh bộ 9 tệp Excel theo mẫu Import chuẩn của MISA AMIS (Thu/Chi tiền gửi, Mua dịch vụ, Chứng từ NVK, CCDC, Giảm thuế GTGT, Chuyển tiền nội bộ, Danh mục KH/NCC). | Cho phép kế toán **Xem trước & Chỉnh sửa (Preview)** trên Web trước khi tải tệp `.xlsx` / `.zip`; định hướng kết nối Open API MISA khi đăng ký. |
| **Chiều Lấy về từ MISA (Inbound)** | Đồng bộ Danh mục (Hệ thống tài khoản, KH, NCC, VTHH) và Báo cáo tài chính / Sổ cái (`B01`, `B02`, `B03`, Sổ chi tiết tiền, Công nợ, Tồn kho). | Đồng bộ định kỳ về schema `amis.*` để phục vụ kiểm soát rủi ro (`FTR-005`), dự báo dòng tiền (`FTR-006`) và cổng tra cứu (`FTR-007`). |

## 3. Cấu trúc bảng dữ liệu dự kiến (`amis.*`)
- `amis.chart_of_accounts`: Hệ thống tài khoản kế toán theo từng doanh nghiệp (phân biệt cây tài khoản TT133 và TT200).
- `amis.partners` & `amis.inventory_items`: Danh mục KH, NCC, Vật tư hàng hóa đồng bộ từ MISA làm nguồn gốc cho thuật toán khớp đối tác.
- `amis.voucher_drafts`: Chứng từ nháp sinh tự động chờ kế toán kiểm duyệt trước khi xuất.
- `amis.export_batches`: Lịch sử các đợt kết xuất tệp đẩy vào MISA (ai xuất, kỳ nào, bao nhiêu chứng từ).
- `amis.report_snapshots`: Dữ liệu chụp các báo cáo chuẩn từ MISA phục vụ đối chiếu tự động.

## 4. Cần chốt thêm với Kế toán
- [ ] Khác biệt chi tiết về tài khoản định khoản và cột mẫu Excel Import MISA giữa khách hàng dùng **Thông tư 133** (TK `154`, `6421`, `6422`...) và **Thông tư 200** (`621`, `622`, `627`, `641`, `642`...).
- [ ] Quy tắc đánh số chứng từ riêng theo từng khách hàng (có khách hàng yêu cầu đánh lại từ `001` mỗi tháng, có khách hàng đánh nối tiếp cả năm không?).
- [ ] Danh sách các nghiệp vụ định kỳ muốn tự động sinh chứng từ 100% (hạch toán lương, trích BHXH, phân bổ 242, khấu hao 214, phí ngân hàng).

## 5. Tiêu chí nghiệm thu dự kiến
- [ ] Tệp Excel xuất ra nạp trực tiếp vào MISA AMIS thành công 100% dòng hợp lệ, không báo lỗi lệch cột hoặc sai dòng tiêu đề.
- [ ] Số liệu báo cáo đồng bộ từ MISA về hệ thống khớp 100% đến từng đồng với số hiển thị trực tiếp trên giao diện MISA AMIS.
