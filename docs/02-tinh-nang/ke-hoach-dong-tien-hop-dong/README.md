# Kế hoạch dòng tiền và Tự động hóa Hợp đồng

- **Mã tính năng:** `FTR-006`
- **Phân hệ / DB Schema:** `cflow`
- **Nền tảng triển khai:** Web Portal
- **Trạng thái nghiệp vụ:** `Dự thảo` — Kế thừa ý tưởng từ [SDR v2.5.0 — Mục 4.1 & 4.2](../../99-lich-su/sdr-v2.5.0.md), chờ rà soát biểu mẫu pháp lý chuẩn.

---

## 1. Mục tiêu & Bài toán nghiệp vụ
Hỗ trợ kế toán quản trị và chủ doanh nghiệp lập kế hoạch dự kiến thu chi trong kỳ, trình Ban Giám đốc phê duyệt các khoản chi phát sinh, đồng thời tự động điền thông tin pháp nhân/đối tác để sinh bộ hồ sơ hợp đồng và biên bản nghiệm thu đi kèm giao dịch, giảm thời gian soạn thảo văn bản thủ công.

## 2. Phạm vi chức năng chính
1. **Lập kế hoạch & Phê duyệt Dự kiến thu chi:**
   - Tổng hợp dòng tiền dự thu / dự chi từ công nợ đến hạn và đề xuất chi mới.
   - Bảng điều khiển cân đối dòng tiền dự kiến (Thặng dư / Thiếu hụt) và danh sách khoản chờ Ban Giám đốc duyệt.
2. **Sinh văn bản & Hợp đồng theo mẫu chuẩn:**
   - Tự động trộn dữ liệu doanh nghiệp (`core.companies`) và đối tác/nhân sự vào biểu mẫu chuẩn (Hợp đồng kinh tế, Biên bản bàn giao nghiệm thu, Hợp đồng lao động, Hồ sơ đề nghị vay vốn, Hợp đồng thuê dịch vụ/hạ tầng).
   - Xuất tệp văn bản định dạng Word chuẩn (`.docx`) phục vụ chỉnh sửa, in ấn hoặc ký số.

## 3. Cấu trúc bảng dữ liệu dự kiến (`cflow.*`)
- `cflow.cash_plans` & `cflow.cash_plan_items`: Kỳ kế hoạch dòng tiền, các khoản mục dự thu/dự chi và trạng thái phê duyệt (`Draft`, `PendingApproval`, `Approved`, `Rejected`).
- `cflow.doc_templates`: Kho biểu mẫu văn bản có quản lý phiên bản (`v1`, `v2`...) và danh sách biến trộn (`{{CompanyName}}`, `{{PartnerTaxCode}}`, `{{ContractAmount}}`...).
- `cflow.generated_contracts`: Hồ sơ hợp đồng/biên bản đã sinh gắn với khoản thu chi hoặc chứng từ kế toán.

## 4. Cần chốt thêm với Kế toán & Pháp chế
- [ ] Bộ tệp mẫu `.docx` chuẩn pháp lý cho từng loại hợp đồng và biên bản nghiệm thu.
- [ ] Phân quyền phê duyệt (ngưỡng số tiền nào Kế toán trưởng duyệt, ngưỡng nào bắt buộc Giám đốc duyệt).
