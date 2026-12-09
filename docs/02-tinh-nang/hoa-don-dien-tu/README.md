# Hóa đơn điện tử và Bảng kê Mua vào / Bán ra

- **Mã tính năng:** `FTR-002`
- **Phân hệ / DB Schema:** `etax` *(thay thế định danh schema `fdi` cũ theo [ADR-001](../../01-kien-truc/quyet-dinh/ADR-001-quy-uoc-phan-he-va-db-schema.md))*
- **Nền tảng triển khai:** Desktop Suite (`WPF .NET 8`) đồng bộ cổng thuế + Web Portal hiển thị & đối chiếu
- **Trạng thái nghiệp vụ:** `Dự thảo` — Chờ kế toán xác nhận quy tắc hóa đơn điều chỉnh/thay thế và kiểm tra rủi ro MST.

---

## 1. Mục tiêu & Bài toán nghiệp vụ
Thay thế hoàn toàn công cụ FDI cũ bằng phân hệ `etax` tự chủ: tự động đăng nhập cổng Hóa đơn điện tử Tổng cục Thuế (`hoadondientu.gdt.gov.vn`), tải toàn bộ hóa đơn mua vào/bán ra (dữ liệu chi tiết dòng hàng + tệp XML gốc + bản thể hiện PDF), lập lịch đồng bộ định kỳ và cung cấp bảng kê chuẩn phục vụ hạch toán, kê khai thuế.

## 2. Đầu vào & Đầu ra

| Chiều dữ liệu | Nguồn / Đích | Định dạng | Ghi chú |
| :--- | :--- | :--- | :--- |
| **Đầu vào** | Cổng HĐĐT Tổng cục Thuế (qua WPF `etax`); hoặc tệp nén XML / Bảng kê Excel tải sẵn | API JSON Cổng Thuế, `.xml`, `.zip`, `.xlsx` | Hỗ trợ đồng bộ theo khoảng ngày, lập lịch tự động theo MST. |
| **Đầu ra** | Cơ sở dữ liệu `etax.invoices`, `etax.invoice_items`; Kho tệp XML/PDF gốc; Bảng kê Mua vào / Bán ra chuẩn | Dữ liệu PostgreSQL, tệp `.xlsx`, `.pdf`, `.xml` | Liên kết sang `FTR-004` (`amis`) và `FTR-005` (`audit`). |

## 3. Quy tắc xử lý cốt lõi
1. **Khóa chống trùng hóa đơn:** Định danh duy nhất một hóa đơn dựa trên tổ hợp `(MST người bán, Mẫu số, Ký hiệu, Số hóa đơn, Ngày lập)` kết hợp mã CQT / UUID trên cổng thuế.
2. **Quản lý vòng đời trạng thái hóa đơn:** Phân biệt rõ *Hóa đơn mới*, *Hóa đơn bị thay thế*, *Hóa đơn thay thế*, *Hóa đơn bị điều chỉnh*, *Hóa đơn điều chỉnh*, *Hóa đơn đã hủy*. Không cộng trùng doanh số/thuế của hóa đơn đã hủy hoặc đã bị thay thế vào bảng kê.
3. **Quản lý chứng từ gốc (Original Assets):** Lưu trữ cặp tệp `.xml` (pháp lý gốc) và `.pdf` (bản đọc trực quan) theo cấu trúc chuẩn hóa theo MST và kỳ tháng/quý, cho phép mở xem hoặc tải hàng loạt từ cả WPF và Web.

## 4. Cấu trúc bảng dữ liệu dự kiến (`etax.*`)
- `etax.portal_credentials`: Cấu hình kết nối cổng thuế theo từng doanh nghiệp (mã hóa bảo mật thông tin xác thực).
- `etax.sync_schedules` & `etax.sync_runs`: Cấu hình lịch chạy tự động và nhật ký từng phiên cào dữ liệu.
- `etax.invoices`: Thông tin chung hóa đơn (mua vào / bán ra, ký hiệu, số HĐ, ngày lập, MST đối tác, tiền chưa thuế, tiền thuế, tổng thanh toán, trạng thái CQT).
- `etax.invoice_items`: Chi tiết từng dòng hàng hóa/dịch vụ, đơn vị tính, số lượng, đơn giá, thuế suất (`0%`, `5%`, `8%`, `10%`, `KCT`, `KKKNT`).
- `etax.invoice_assets`: Đường dẫn và mã băm (`SHA-256`) của tệp XML/PDF gốc.

## 5. Cần chốt thêm với Kế toán
- [ ] Quy tắc lên bảng kê và định khoản khi gặp **Hóa đơn điều chỉnh tăng/giảm** (ghi âm hay ghi đảo vế, kỳ kê khai áp dụng tại tháng gốc hay tháng phát sinh hóa đơn điều chỉnh?).
- [ ] Xử lý hóa đơn có nhiều mức thuế suất trên cùng một hóa đơn hoặc có dòng chiết khấu thương mại, phụ phí.
- [ ] Xử lý hóa đơn mua hàng không qua cổng HĐĐT thông thường (vé máy bay, phí ngân hàng thu thẳng trên sao kê, tờ khai nhập khẩu).
- [ ] Mẫu xuất Excel Bảng kê Mua vào / Bán ra chuẩn nội bộ THL để toàn bộ kế toán viên dùng thống nhất.

## 6. Tiêu chí nghiệm thu dự kiến
- [ ] Số lượng hóa đơn và tổng tiền trước thuế / tiền thuế GTGT đồng bộ về khớp 100% với kết quả tra cứu trực tiếp trên cổng Tổng cục Thuế trong cùng kỳ.
- [ ] Bóc tách đầy đủ dòng hàng chi tiết từ XML gốc và tải thành công bộ tệp XML/PDF lưu trữ.
