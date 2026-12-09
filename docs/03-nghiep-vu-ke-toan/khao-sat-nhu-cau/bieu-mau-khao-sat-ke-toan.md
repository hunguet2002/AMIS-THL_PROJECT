# Biểu mẫu Khảo sát Nhu cầu Phát triển Tính năng Kế toán

*(Biểu mẫu chuẩn dùng để thu thập thực tế vận hành, điểm nghẽn thời gian và quy tắc kiểm soát rủi ro từ đội ngũ kế toán phụ trách doanh nghiệp)*

---

## Phần 1: Hồ sơ Doanh nghiệp phụ trách
1. **Quy mô phụ trách:** Dưới 5 công ty | 5–10 công ty | 10–20 công ty | Trên 20 công ty.
2. **Cơ cấu ngành nghề khách hàng:** Thương mại | Dịch vụ | Sản xuất | Xây lắp, công trình.
3. **Chế độ kế toán áp dụng:** Thông tư `133/2016/TT-BTC` | Thông tư `200/2014/TT-BTC` | Định hướng chuyển đổi Thông tư mới khi có hiệu lực.

## Phần 2: Nguồn dữ liệu thô & Điểm nghẽn thời gian
1. **Định dạng và kênh tiếp nhận chứng từ hàng tháng:**
   - Hóa đơn mua vào / bán ra (`XML`, `PDF`, `Excel`, ảnh/giấy).
   - Sao kê ngân hàng (`Excel eBanking`, `PDF có dấu`, bản cứng) và danh sách ngân hàng gặp thường xuyên nhất.
   - Bảng lương / chấm công, Hợp đồng kinh tế, Sổ thu chi nội bộ, Tờ khai thuế / Tờ khai hải quan.
2. **Đánh giá khâu tốn thời gian & dễ sai sót nhất (Thang điểm 1–5):**
   - Tải hóa đơn, tờ khai từ cổng thuế về máy.
   - Làm sạch và chuẩn hóa sao kê đa ngân hàng.
   - Đọc diễn giải sao kê để xác định đối tác và tài khoản hạch toán.
   - Nhập liệu chứng từ vào MISA AMIS.
   - Kiểm tra hóa đơn hủy/thay thế/điều chỉnh và rủi ro MST nhà cung cấp.

## Phần 3: Nhu cầu Tự động định khoản lên MISA AMIS
1. **Các nghiệp vụ lặp lại muốn tự động hóa 100%:** Phí/lãi ngân hàng; Thu tiền KH / Chi trả NCC khớp mã; Chi phí cố định hàng tháng; Lương & BHXH; Khấu hao TSCĐ & phân bổ CCDC (`242`).
2. **Quy ước đặc thù theo từng khách hàng dễ bị quên nếu không có máy nhắc:** Phân tách kho theo chi nhánh, gắn mã dự án/công trình/khoản mục chi phí...
3. **Cơ chế đẩy dữ liệu mong muốn:** Bảng xem trước (Preview) duyệt trên Web → Xuất tệp Excel chuẩn Import AMIS → Đồng bộ API trực tiếp.

## Phần 4: Đối chiếu "Số đúng" & Cảnh báo "Số phù hợp"
1. **Điểm nghẽn đối soát thường gặp:** Lệch số dư sao kê vs sổ phụ MISA; Trùng lệnh chuyển tiền nội bộ; Thanh toán gộp nhiều hóa đơn hoặc thanh toán từng phần.
2. **Cảnh báo rủi ro thuế ("Số phù hợp"):** Tỷ lệ Giá vốn/Doanh thu bất thường; Tồn quỹ tiền mặt (`111`) quá lớn hoặc âm quỹ theo thời điểm; Hóa đơn từ doanh nghiệp rủi ro thuế/ngừng hoạt động; Công nợ treo quá hạn; Chi phí quản lý/bán hàng tăng đột biến.
3. **Cảnh báo thiếu chứng từ:** Chuyển khoản thiếu hóa đơn/hợp đồng; Hóa đơn giá trị lớn thiếu chứng từ thanh toán không dùng tiền mặt; Xuất bán thiếu phiếu xuất kho.

## Phần 5: Báo cáo cho Ban Giám đốc & Doanh nghiệp Khách hàng
1. **Báo cáo định kỳ khách hàng quan tâm nhất:** Tóm tắt Doanh thu - Chi phí - Lợi nhuận tạm tính; Số thuế dự kiến phải nộp (GTGT, TNDN, TNCN); Tuổi nợ phải thu/phải trả; Tồn kho; Dòng tiền thực tế.
2. **Dashboard quản lý tiến độ nội bộ:** Trạng thái xử lý hồ sơ tháng của từng công ty (*Đã lấy dữ liệu thô → Đã đối soát → Đã lên MISA → Đã hoàn thành báo cáo*) và cảnh báo hạn nộp tờ khai thuế.
