# Kiểm soát rủi ro ("Số đúng & Số phù hợp")

- **Mã tính năng:** `FTR-005`
- **Phân hệ / DB Schema:** `audit`
- **Nền tảng triển khai:** Web Portal + Background Audit Engine
- **Trạng thái nghiệp vụ:** `Đang khảo sát` — Đang thu thập ngưỡng cảnh báo thực tế từ đội ngũ kế toán theo định hướng cuộc họp 24/11/2026.

---

## 1. Mục tiêu & Bài toán nghiệp vụ
Kế toán dịch vụ không chỉ cần nhập liệu nhanh (**"Số đúng"** về mặt cộng trừ, khớp sao kê và tờ khai) mà còn cần phát hiện sớm các chỉ số bất thường về thuế và quản trị (**"Số phù hợp"**) cũng như rà soát **Hồ sơ chứng từ còn thiếu** để yêu cầu khách hàng bổ sung kịp thời trước kỳ thanh kiểm tra thuế.

## 2. Ba nhóm kiểm soát tự động

### 2.1. Kiểm soát "Số đúng" (Đối chiếu chéo dữ liệu)
- Đối chiếu Số dư & Phát sinh Sổ phụ Ngân hàng trên MISA (`TK 112`) ↔ Sao kê gốc (`bank`).
- Đối chiếu Bảng kê Hóa đơn Mua vào / Bán ra (`etax`) ↔ Sổ cái thuế GTGT (`TK 133`, `TK 3331`) ↔ Tờ khai `01/GTGT` đã nộp.
- Phát hiện thời điểm **Quỹ tiền mặt (`TK 111`) bị âm** tại bất kỳ ngày nào trong kỳ.

### 2.2. Kiểm soát "Số phù hợp" (Cảnh báo chỉ số rủi ro thuế)
- **Tồn quỹ tiền mặt ảo quá lớn:** Số dư `TK 111` cao bất hợp lý trong khi doanh nghiệp vẫn đi vay ngân hàng phát sinh chi phí lãi vay (`TK 635`).
- **Biến động tỷ lệ Giá vốn / Doanh thu hoặc Chi phí quản lý:** Lệch vượt ngưỡng chuẩn của ngành nghề (Thương mại, Dịch vụ, Sản xuất, Xây lắp).
- **Rủi ro nhà cung cấp:** Hóa đơn mua vào từ MST có trạng thái ngừng hoạt động, bỏ địa chỉ kinh doanh hoặc thuộc danh sách cảnh báo rủi ro cao về thuế.
- **Công nợ treo quá hạn:** Khoản phải thu (`131`), phải trả (`331`), tạm ứng (`141`) treo lâu ngày không biến động.

### 2.3. Cảnh báo Hồ sơ chứng từ còn thiếu (Checklist bàn giao khách hàng)
- Có lệnh chi chuyển khoản ngân hàng cho đối tác nhưng chưa thấy hóa đơn đầu vào / hợp đồng tương ứng.
- Hóa đơn mua vào có tổng thanh toán **từ ngưỡng quy định của Luật Thuế GTGT trở lên** nhưng chưa có chứng từ thanh toán không dùng tiền mặt.
- Xuất hóa đơn bán hàng hóa nhưng kho bị âm hoặc thiếu phiếu nhập/xuất kho tương ứng.

## 3. Cấu trúc bảng dữ liệu dự kiến (`audit.*`)
- `audit.rule_definitions`: Danh mục quy tắc kiểm toán và công thức kiểm tra.
- `audit.company_thresholds`: Ngưỡng cảnh báo tùy chỉnh riêng cho từng ngành nghề / từng doanh nghiệp khách hàng.
- `audit.findings`: Danh sách cảnh báo phát hiện được theo kỳ (Mức độ: `Thông tin` | `Cảnh báo` | `Nghiêm trọng`, kèm giải trình của kế toán phụ trách).
- `audit.missing_doc_items`: Danh sách chứng từ còn thiếu dùng để xuất biên bản nhắc khách hàng bổ sung hàng tháng.

## 4. Cần chốt thêm với Kế toán
- [ ] Khung tỷ lệ ngưỡng an toàn (Giá vốn/Doanh thu, Tồn quỹ tiền mặt tối đa...) phân theo 4 nhóm ngành: *Thương mại, Dịch vụ, Sản xuất, Xây lắp*.
- [ ] Ngưỡng giá trị hóa đơn bắt buộc thanh toán không dùng tiền mặt cập nhật theo quy định Luật Thuế GTGT hiệu lực mới nhất theo từng thời kỳ chứng từ.
- [ ] Mẫu báo cáo "Danh sách hồ sơ chứng từ cần bổ sung" gửi cho khách hàng cuối mỗi tháng/quý.
