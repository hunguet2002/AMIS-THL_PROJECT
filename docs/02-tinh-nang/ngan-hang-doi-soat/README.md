# Ngân hàng và Đối soát dòng tiền

- **Mã tính năng:** `FTR-001`
- **Phân hệ / DB Schema:** `bank`
- **Nền tảng triển khai:** Web Portal (`Angular` + `.NET 8 API`)
- **Trạng thái nghiệp vụ:** `Dự thảo` — Chờ kế toán xác nhận danh sách ngân hàng ưu tiên & quy tắc đa công ty.
- **Tài liệu tham khảo lịch sử:** [SDR v2.5.0 — Mục II & III](../../99-lich-su/sdr-v2.5.0.md)

---

## 1. Mục tiêu & Bài toán nghiệp vụ
Kế toán phụ trách nhiều doanh nghiệp phải xử lý sao kê hàng tháng từ nhiều ngân hàng có cấu trúc cột khác nhau. Tính năng giúp đọc tự động tệp sao kê, nhận diện đối tác, gợi ý tài khoản hạch toán, gộp lệnh chuyển tiền nội bộ và kiểm soát khớp tuyệt đối số dư ngân hàng ($\Delta = 0$) trước khi đẩy vào MISA AMIS.

## 2. Đầu vào & Đầu ra

| Chiều dữ liệu | Nguồn / Đích | Định dạng | Ghi chú |
| :--- | :--- | :--- | :--- |
| **Đầu vào** | Tệp sao kê tải từ eBanking; Danh mục đối tác & tài khoản ngân hàng công ty (`core.*`) | `.xlsx`, `.xls`, `.csv` *(định hướng mở rộng PDF)* | Nhiều cấu trúc dòng tiêu đề khác nhau tùy ngân hàng. |
| **Đầu ra** | Giao dịch đã chuẩn hóa (`bank.transactions`), Dashboard đối soát số dư, dữ liệu nguồn cho `FTR-004` (`amis`) | Bảng dữ liệu & Tệp xuất Thu/Chi tiền gửi, Chuyển tiền nội bộ | Chặn xuất chứng từ nếu số dư cuối kỳ lệch so với sao kê. |

## 3. Quy tắc xử lý cốt lõi (Đang đề xuất chuẩn hóa)
1. **Nhận diện cột tự động (Auto-Mapping Heuristic):** Chấm điểm từ khóa để tự xác định cột *Ngày giao dịch*, *Phát sinh Nợ (Chi)*, *Phát sinh Có (Thu)*, *Diễn giải*, *Số dư*.
2. **Khớp đối tác nhiều cấp độ:** Ưu tiên theo thứ tự: Mã số thuế trong nội dung → Số tài khoản thụ hưởng → Tên pháp nhân rút gọn → Mã KH/NCC nội bộ → Từ khóa thương hiệu → Gán mã vãng lai (`KHLE` / `NCCLE`) để kế toán duyệt tay.
3. **Nhận diện chuyển tiền nội bộ:** Khi tài khoản trích nợ và tài khoản thụ hưởng thuộc cùng một doanh nghiệp, gộp cặp giao dịch Thu - Chi thành **01 chứng từ Chuyển tiền nội bộ** duy nhất để không bị nhân đôi phát sinh.
4. **Kiểm soát cân bằng số dư:**
   $$\text{Số dư cuối sổ} = \text{Số dư đầu kỳ} + \sum \text{Thu} - \sum \text{Chi}$$
   Bắt buộc $|\text{Số dư cuối sổ} - \text{Số dư sao kê}| = 0$.

## 4. Cấu trúc bảng dữ liệu dự kiến (`bank.*`)
- `bank.company_accounts`: Danh sách số tài khoản ngân hàng của từng doanh nghiệp và tài khoản kế toán tương ứng (VD: `11211`, `11212`).
- `bank.statement_imports`: Lịch sử các lần tải tệp sao kê, kỳ dữ liệu, mã băm tệp gốc.
- `bank.transactions`: Chi tiết từng dòng giao dịch đã chuẩn hóa, trạng thái khớp đối tác và tài khoản định khoản gợi ý.
- `bank.reconciliations`: Kết quả chốt đối soát số dư đầu kỳ, tổng thu, tổng chi, cuối kỳ theo tháng.

## 5. Cần chốt thêm với Kế toán
- [ ] Danh sách Top 6–8 ngân hàng phổ biến nhất cần cam kết hỗ trợ 100% mẫu Excel eBanking (Vietcombank, Techcombank, BIDV, MBBank, VPBank, ACB, VietinBank...).
- [ ] Xử lý sao kê khách hàng gửi bằng **PDF có đóng dấu hoặc ảnh chụp** (tỷ lệ gặp thực tế từ khảo sát để quyết định độ ưu tiên OCR).
- [ ] Quy tắc tách phí ngân hàng đi kèm giao dịch (phí chuyển tiền, phí thẻ quốc tế) theo Thông tư 133 và Thông tư 200.
- [ ] Cách xử lý trường hợp chuyển tiền nội bộ khác ngày (tiền trừ ngân hàng A cuối ngày 30 nhưng báo có ở ngân hàng B vào ngày 01 tháng sau).

## 6. Tiêu chí nghiệm thu dự kiến
- [ ] Đọc đúng 100% số dòng và số tiền trên bộ mẫu sao kê ẩn danh của các ngân hàng trong danh sách cam kết.
- [ ] Phát hiện và chặn 100% trường hợp lệch số dư cuối kỳ ($\Delta \ne 0$), chỉ rõ dòng nghi vấn.
- [ ] Không sinh trùng phiếu thu/chi đối với các cặp giao dịch chuyển tiền nội bộ cùng công ty.
