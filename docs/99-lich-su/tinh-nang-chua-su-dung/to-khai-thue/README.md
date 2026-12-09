# Tờ khai thuế và Thông báo thuế

- **Mã tính năng:** `FTR-003`
- **Phân hệ / DB Schema:** `etax`
- **Nền tảng triển khai:** Desktop Suite (`WPF .NET 8`) + Web Portal tra cứu & đối chiếu
- **Trạng thái nghiệp vụ:** `Dự thảo` — Phân hệ mở rộng trực tiếp cùng `FTR-002` trong kiến trúc thay thế công cụ FDI cũ.

---

## 1. Mục tiêu & Bài toán nghiệp vụ
Bên cạnh hóa đơn điện tử, kế toán dịch vụ quản lý hàng chục doanh nghiệp cần thu thập đầy đủ **Tờ khai thuế đã nộp**, **Thông báo tiếp nhận / chấp nhận của Cơ quan Thuế**, **Giấy nộp tiền vào NSNN** và **Tình hình nghĩa vụ thuế** từ cổng Thuế điện tử (`thuedientu.gdt.gov.vn`) để lưu trữ hồ sơ pháp lý và đối chiếu với sổ cái kế toán (TK `133`, `3331`, `3334`, `3335`).

## 2. Đầu vào & Đầu ra

| Chiều dữ liệu | Nguồn / Đích | Định dạng | Ghi chú |
| :--- | :--- | :--- | :--- |
| **Đầu vào** | Cổng Thuế điện tử (`thuedientu.gdt.gov.vn`) hoặc tệp tờ khai XML xuất từ HTKK | `.xml`, `.pdf`, dữ liệu tra cứu cổng thuế | Tra cứu theo MST, sắc thuế và kỳ tính thuế (Tháng / Quý / Năm). |
| **Đầu ra** | Danh mục tờ khai (`etax.tax_declarations`), chỉ tiêu tờ khai chính, thông báo CQT và bảng đối chiếu lệch Thuế ↔ Sổ kế toán | Dữ liệu PostgreSQL, Hồ sơ lưu trữ XML/PDF, Báo cáo đối chiếu | Phục vụ kiểm tra chéo với bảng kê `FTR-002` và báo cáo MISA `FTR-004`. |

## 3. Phạm vi loại tờ khai dự kiến hỗ trợ theo giai đoạn
1. **Ưu tiên 1 (Hàng tháng / Hàng quý):**
   - Tờ khai thuế GTGT (`01/GTGT` — Phụ lục giảm thuế GTGT nếu có).
   - Tờ khai thuế TNCN khấu trừ tại nguồn (`05/KK-TNCN`).
2. **Ưu tiên 2 (Quyết toán năm & Nghĩa vụ thuế):**
   - Bộ Báo cáo tài chính nộp thuế (TT133 / TT200).
   - Quyết toán thuế TNDN (`03/TNDN`) và Quyết toán thuế TNCN (`05/QTT-TNCN`).
   - Tra cứu sổ theo dõi nghĩa vụ thuế (số thuế còn phải nộp / nộp thừa / tiền chậm nộp).

## 4. Cấu trúc bảng dữ liệu dự kiến (`etax.*`)
- `etax.tax_declarations`: Mã tờ khai, tên tờ khai, kỳ tính thuế, lần nộp (chính thức / bổ sung lần $n$), ngày nộp, mã giao dịch điện tử, trạng thái CQT chấp nhận.
- `etax.tax_declaration_metrics`: Các chỉ tiêu số học trọng yếu bóc tách từ XML (VD: Chỉ tiêu `[22]`, `[23]`, `[24]`, `[25]`, `[27]`, `[32]`, `[36]`, `[40]`, `[43]` trên tờ khai `01/GTGT`).
- `etax.tax_notices`: Thông báo bước 1 (tiếp nhận) và bước 2 (chấp nhận / không chấp nhận) đính kèm tờ khai.
- `etax.tax_payments`: Giấy nộp tiền vào ngân sách nhà nước.

## 5. Cần chốt thêm với Kế toán
- [ ] Danh sách chính xác các mã tờ khai phát sinh thường xuyên nhất ở tệp khách hàng hiện tại của THL.
- [ ] Các chỉ tiêu bắt buộc phải bóc tách từ XML tờ khai `01/GTGT` để đối chiếu tự động với TK `1331` và `33311` trên MISA AMIS.
- [ ] Quy tắc cảnh báo khi tờ khai nộp bổ sung làm thay đổi số thuế khấu trừ chuyển kỳ sau (chỉ tiêu `[43]` kỳ trước lệch với chỉ tiêu `[22]` kỳ này).

## 6. Tiêu chí nghiệm thu dự kiến
- [ ] Tải và lưu trữ đúng cặp Tờ khai XML gốc kèm Thông báo chấp nhận của CQT theo đúng cấu trúc thư mục doanh nghiệp/kỳ thuế.
- [ ] Bóc tách chính xác 100% các chỉ tiêu số tiền trên tờ khai `01/GTGT` chuẩn HTKK mới nhất để đối chiếu với bảng kê hóa đơn.
