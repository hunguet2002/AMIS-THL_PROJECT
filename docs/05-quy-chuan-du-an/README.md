# 05. Quy chuẩn Quản trị Dự án & Vận hành Git

Tài liệu này quy định cách tổ chức nhánh, đặt tên Commit, gắn thẻ phiên bản (Tag) và đồng bộ giữa **Repo Tài liệu & Quy hoạch (`AMIS-THL_PROJECT`)** với **Repo Mã nguồn (`amis-accounting-assistant`)**.

---

## 1. Hệ thống Mã định danh Xuyên suốt

Mọi thảo luận, tài liệu, nhánh Git và Pull Request đều dùng chung bộ mã định danh chuẩn để dễ truy vết:

| Loại đối tượng | Định dạng mã | Ví dụ | Nơi quản lý gốc |
| :--- | :--- | :--- | :--- |
| **Phân hệ / DB Schema** | `3–6 ký tự chữ thường` | `core`, `etax`, `bank`, `amis`, `audit`, `cflow`, `portal` | [Quy ước Phân hệ & DB](../01-kien-truc/quy-uoc-phan-he-va-db.md) |
| **Đề xuất Kiến trúc** | `RFC-xxx` | `RFC-001` | [01-kien-truc/de-xuat](../01-kien-truc/de-xuat/README.md) |
| **Quyết định Kiến trúc** | `ADR-xxx` | `ADR-001`, `ADR-002` | [01-kien-truc/quyet-dinh](../01-kien-truc/quyet-dinh/README.md) |
| **Tính năng sản phẩm** | `FTR-xxx` | `FTR-001` .. `FTR-007` | [02-tinh-nang](../02-tinh-nang/README.md) |
| **Quy tắc định khoản** | `RULE-xxx` | `RULE-001` | [Danh mục quy tắc hạch toán](../03-nghiep-vu-ke-toan/danh-muc-quy-tac-hach-toan.md) |
| **Tiêu chí kiểm soát** | `CHK-xxx` | `CHK-001`, `CHK-101`, `CHK-201` | [Bộ tiêu chí kiểm soát](../03-nghiep-vu-ke-toan/bo-tieu-chi-kiem-soat-so-lieu.md) |

---

## 2. Quy tắc Nhánh Git (Branching Strategy)

1. **`main`:** Nhánh chính thức, chỉ chứa tài liệu và cấu trúc đã được rà soát thông qua Pull Request.
2. **Nhánh phát triển tích hợp** (ví dụ `hungtn/dev` hoặc `dev`): Nơi tổng hợp và rà soát các đợt cập nhật lớn trước khi gộp vào `main`.
3. **Nhánh công việc ngắn hạn theo chủ đề:**
   - Cập nhật kiến trúc: `arch/rfc-001-modular-schema`
   - Đặc tả tính năng / nghiệp vụ: `docs/ftr-003-to-khai-thue`, `docs/rule-tt133-mapping`
   - Trên repo mã nguồn: `feat/etax-declaration-sync`, `fix/bank-balance-diff`

---

## 3. Quy tắc Commit Message (Conventional Commits)

Cấu trúc chuẩn: `<loại>(<mã-phân-hệ>): <mô tả ngắn gọn>`

- `docs(arch): khởi tạo kiến trúc v2.0 và quy ước multi-schema`
- `docs(etax): bổ sung đặc tả FTR-003 đồng bộ tờ khai thuế`
- `docs(accounting): cập nhật quy tắc RULE-005 phân loại CCDC sau họp kế toán`
- `feat(etax): chuyển repository WPF từ schema fdi sang etax`
- `fix(bank): xử lý lệch ngày giao dịch chuyển tiền nội bộ`

---

## 4. Quy tắc Gắn thẻ Phiên bản (Git Tags)

- Mỗi khi chốt một thế hệ kiến trúc hoặc phát hành bản lớn của phần mềm, gắn Git Tag đồng bộ:
  - Tag kiến trúc: `arch-v1.0`, `arch-v2.0`
  - Tag phiên bản sản phẩm: `v2.5.0`, `v2.6.0`, `v3.0.0`

---

## 5. Quy định Bảo mật & An toàn Dữ liệu (Bắt buộc)

Vì `AMIS-THL_PROJECT` đang để ở chế độ **Public**:
1. **Không commit chứng từ thật:** Không đẩy tệp XML/PDF hóa đơn thật, sao kê ngân hàng thật hoặc tệp Excel chứa danh sách khách hàng thật của công ty lên Git.
2. **Không commit thông tin nhạy cảm:** Mật khẩu cổng thuế, token MISA, chuỗi kết nối PostgreSQL (`ConnectionString`), địa chỉ IP/SSH của VPS.
3. **Ẩn danh toàn bộ ví dụ minh họa:** Sử dụng tên doanh nghiệp giả lập (`Công ty TNHH Mẫu Alpha`, `MST: 0109999999`) khi viết ví dụ định khoản hoặc test case.
