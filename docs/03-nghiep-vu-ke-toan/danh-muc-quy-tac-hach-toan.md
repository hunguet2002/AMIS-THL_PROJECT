# Danh mục Quy tắc Hạch toán và Sinh Chứng từ (`RULE-xxx`)

Bảng dưới đây tổng hợp các quy tắc định khoản và xử lý chứng từ dùng chung.
> **Quy ước:** Chỉ các dòng có trạng thái **`Đã xác nhận`** mới được bật tự động định khoản 100%; các dòng **`Chờ xác nhận`** chỉ hiển thị ở chế độ *Gợi ý để kế toán duyệt tay*.

---

## 1. Quy tắc Định khoản tự động từ Sao kê & Hóa đơn

| Mã Quy tắc | Tình huống nhận diện | Định khoản đề xuất (`TT200`) | Định khoản đề xuất (`TT133`) | Phân hệ | Trạng thái |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`RULE-001`** | Phí chuyển tiền, phí duy trì tài khoản thu trực tiếp trên sao kê ngân hàng | Nợ `6425` (hoặc `6427`) / Có `1121` | Nợ `6422` / Có `1121` | `bank`, `amis` | Chờ xác nhận TK chi tiết |
| **`RULE-002`** | Lãi tiền gửi không kỳ hạn ngân hàng trả cuối tháng | Nợ `1121` / Có `515` | Nợ `1121` / Có `515` | `bank`, `amis` | Chờ xác nhận |
| **`RULE-003`** | Chuyển tiền qua lại giữa hai tài khoản ngân hàng của cùng doanh nghiệp | Nợ `1121` (NH nhận) / Có `1121` (NH chuyển) — Gộp 01 chứng từ duy nhất | Tương tự `TT200` | `bank`, `amis` | Chờ xác nhận ngoại lệ lệch ngày |
| **`RULE-004`** | Nhận tiền vay / giải ngân theo hợp đồng vay (`vay`, `HDV`, `giai ngan`) | Nợ `1121` / Có `3411` | Nợ `1121` / Có `3411` | `bank`, `amis` | Chờ xác nhận bộ từ khóa & duyệt tay |
| **`RULE-005`** | Mua công cụ dụng cụ có giá trị dưới ngưỡng TSCĐ (`< 30.000.000 đ`) dùng nhiều kỳ | Nợ `242`, Nợ `1331` / Có `331` (hoặc `1121`) + Khai báo phân bổ CCDC | Tương tự `TT200` | `etax`, `amis` | Chờ xác nhận ngưỡng phân bổ 1 kỳ vs nhiều kỳ |
| **`RULE-006`** | Mua tài sản đủ tiêu chuẩn TSCĐ (`>= 30.000.000 đ`, thời gian sử dụng `> 1 năm`) | Nợ `211`, Nợ `1332` / Có `331` (hoặc `1121`) | Nợ `211`, Nợ `1332` / Có `331` | `etax`, `amis` | Chờ xác nhận |
| **`RULE-007`** | Thanh toán dịch vụ thẻ quốc tế kèm dòng phí xử lý giao dịch ngoại tệ | Tách 2 dòng: Chi phí dịch vụ (`6427`/`6417`) và Phí ngân hàng (`6425`) / Có `1121` | Tách 2 dòng vào `6422` / `6421` | `bank`, `amis` | Chờ xác nhận |

---

## 2. Quy tắc Đánh số Chứng từ đề xuất

*(Tham chiếu đề xuất ban đầu từ [SDR v2.5.0](../99-lich-su/sdr-v2.5.0.md#34-quy-tắc-sinh-số-chứng-từ) — cần chốt cơ chế cấu hình linh hoạt theo từng công ty)*

| Loại chứng từ | Mẫu định dạng đề xuất | Ví dụ (Kỳ Tháng 10/2026) | Trạng thái |
| :--- | :--- | :--- | :--- |
| Phiếu Thu tiền gửi ngân hàng | `{MM}TG{STT_2_3_so}` | `10TG01`, `10TG02` | Chờ xác nhận độ dài STT khi > 99 phiếu/tháng |
| Ủy nhiệm chi / Chi tiền gửi | `{MM}UN{STT_2_3_so}` | `10UN01`, `10UN27` | Chờ xác nhận độ dài STT khi > 99 phiếu/tháng |
| Chuyển tiền nội bộ | `CTNB{STT_5_so}` | `CTNB00001` | Chờ xác nhận reset theo tháng hay theo năm |
| Chứng từ Mua dịch vụ | `VCT{YY}{MM}{STT_3_so}` | `VCT2610015` | Chờ xác nhận |

---

## 3. Lưu ý cấu hình đặc thù theo từng Khách hàng
Theo thực tế khảo sát kế toán, nhiều doanh nghiệp có quy ước riêng (ví dụ: hạch toán tách kho `1561`/`1562` theo chi nhánh, gắn Mã công trình / Mã khoản mục chi phí cho ngành Xây lắp - Sản xuất). Hệ thống cần cho phép:
1. Kế thừa **Bộ quy tắc chuẩn** ở bảng trên làm mặc định.
2. Ghi đè (**Override**) quy tắc riêng theo từng `company_id` mà không ảnh hưởng các công ty khác.
