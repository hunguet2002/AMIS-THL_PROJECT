# Tích hợp MISA AMIS Kế toán

- **Phân hệ phụ trách:** `amis` ([FTR-004](../02-tinh-nang/dong-bo-bao-cao-amis/README.md))
- **Nguồn tham chiếu ban đầu:** [SDR v2.5.0 — Mục VI](../99-lich-su/sdr-v2.5.0.md#vi-hướng-dẫn-9-file-excel-xuất-cho-misa-amis)

---

## 1. Hợp đồng Xuất tệp Excel Import vào MISA AMIS (Outbound)

Bảng dưới đây ghi nhận quy chuẩn cấu trúc 9 tệp Excel xuất ra từ hệ thống để nạp qua chức năng **Nhập từ Excel** trên MISA AMIS:

| STT | Tên tệp xuất chuẩn | Đường dẫn phân hệ trên MISA AMIS | Dòng tiêu đề | Trạng thái xác minh |
| :---: | :--- | :--- | :---: | :--- |
| **1** | `1. Thu tien gui.xlsx` | Tiền gửi → Thu tiền | Dòng `8` | Cần kiểm chứng lại trên bản AMIS mới nhất (TT200 & TT133) |
| **2** | `2. Chi tien gui.xlsx` | Tiền gửi → Chi tiền | Dòng `8` | Cần kiểm chứng lại trên bản AMIS mới nhất (TT200 & TT133) |
| **3** | `3. Mua dich vu chua thanh toan.xlsx` | Mua hàng → Mua dịch vụ | Dòng `3` | Cần kiểm chứng thêm mẫu Mua hàng hóa nhập kho |
| **4** | `4. Chung tu nghiep vu khac.xlsx` | Tổng hợp → Chứng từ nghiệp vụ khác | Dòng `1` | Cần kiểm chứng |
| **5** | `5. CCDC.xlsx` | Công cụ dụng cụ → Khai báo CCDC | Dòng `1` | Cần kiểm chứng |
| **6** | `6. Giam thue GTGT.xlsx` | Thuế → Phụ lục giảm thuế GTGT | Dòng `1` | Cập nhật theo nghị quyết giảm thuế từng năm |
| **7** | `7. Chuyen tien noi bo.xlsx` | Tiền gửi → Chuyển tiền nội bộ | Dòng `8` | Cần kiểm chứng |
| **8** | `8. Danh muc NCC.xlsx` | Danh mục → Nhà cung cấp | Dòng `1` | Cần kiểm chứng |
| **9** | `9. Danh muc KH.xlsx` | Danh mục → Khách hàng | Dòng `1` | Cần kiểm chứng |

> **Lưu ý mở rộng cần bổ sung:** Đối với doanh nghiệp Thương mại và Sản xuất, cần bổ sung thêm hợp đồng tệp mẫu cho **Bán hàng**, **Mua hàng trong nước nhập kho** và **Danh mục Vật tư hàng hóa (VTHH)**.

---

## 2. Hợp đồng Đồng bộ Danh mục & Báo cáo từ MISA AMIS (Inbound)

1. **Nhóm Danh mục nền:** Hệ thống tài khoản, Khách hàng, Nhà cung cấp, Nhân viên, Vật tư hàng hóa, Kho, Tài khoản ngân hàng, Công trình / Khoản mục chi phí.
2. **Nhóm Báo cáo đối chiếu:**
   - Bộ Báo cáo tài chính (`B01-DN` / `B01a-DNN`, `B02`, `B03`, Bảng cân đối tài khoản).
   - Sổ quỹ tiền mặt, Sổ tiền gửi ngân hàng.
   - Tổng hợp & Chi tiết công nợ phải thu (`131`), phải trả (`331`).
   - Tổng hợp tồn kho.
3. **Định hướng kết nối Open API MISA:** Chuẩn bị danh mục trường dữ liệu chuẩn để chuyển dần từ cơ chế tệp trung gian sang kết nối API chính thức của MISA khi doanh nghiệp kích hoạt gói tích hợp.
