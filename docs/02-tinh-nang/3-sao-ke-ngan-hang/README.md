# Sao kê ngân hàng & Lưu trữ Kho Drive (Bước 2)

- **Mã tính năng:** `FTR-001`
- **Phân hệ / DB Schema:** `bank` (hiện lưu manifest tại `storage.FileManifests` & `audit.StorageLogs` trên SQL Server `HUNG_DB3`; tách bảng giao dịch `bank.*` là mục tiêu v2.0)
- **Nền tảng triển khai:** Web Portal (Angular + ASP.NET Core) + Google Drive Công ty
- **Trạng thái nghiệp vụ:** `Đang triển khai kỹ thuật (Bước 2 — Tải, nhận diện & lưu kho Drive)`
- **Ngày cập nhật kỹ thuật:** `2026-12-19`

---

## 1. Mục tiêu & Bài toán nghiệp vụ
Ở **Bước 2 (Tải sao kê ngân hàng)**, kế toán nhận nhiều tệp sao kê Excel/CSV/PDF từ doanh nghiệp (ví dụ 10–12 tệp theo từng tháng `T01..T12`) với tên tệp đặt tự do. Hệ thống tự động:
1. Đọc nội dung tệp sao kê (kế thừa bộ tự động dò cột `MapCols`/`ReadAuto` từ `Engine.cs` cũ) để nhận diện **Ngân hàng**, **Số tài khoản**, **Kỳ (Tháng/Năm)**, **MST**, bóc tách toàn bộ giao dịch (Ngày GD, Ngày hạch toán, Số bút toán, Phát sinh Nợ, Phát sinh Có, Số dư, Đối tác, Nội dung, tách dòng Phí/VAT, đảo ngược thứ tự mới nhất → cũ nhất) và đối chiếu số dư **Đầu kỳ + Thu - Chi = Cuối kỳ (`KHỚP`/`LỆCH`)**.
2. Lưu tệp gốc đã đổi tên chuẩn lên Kho Google Drive:
   ```text
   <ThuMucGocKho>/<MST>/Bước 2 - Tải sao kê ngân hàng/Năm YYYY/<MM>_<MST>_SaoKe_<BankCode>_<AccountNo>_<YYYYMM><ext>
   ```
3. Ghi dữ liệu chuẩn hóa vào **PostgreSQL** (`bank.bank_accounts`, `bank.bank_statements`, `bank.bank_transactions`, có dự phòng Local JSON nếu chưa cấu hình `ConnectionStrings:BankPostgres`/`FdiEInvoicePostgres`).
4. Tự động hợp nhất và đẩy phiên bản gói đồng bộ mới nhất (`04_GoiDongBo_PGlite/ETax_PGlite_Latest_<MST>.json.gz` kèm `SHA-256` & `Revision`) lên Kho Drive để **máy tính khác tự động phát hiện có dữ liệu mới và đồng bộ về PGlite trình duyệt**.

## 2. Đầu vào & Đầu ra

| Chiều dữ liệu | Nguồn / Đích | Định dạng | Ghi chú |
| :--- | :--- | :--- | :--- |
| **Đầu vào** | Kế toán kéo-thả / chọn nhiều tệp trên tab **Sao kê ngân hàng (Bước 2)** | `.xlsx`, `.xlsm`, `.xls`, `.csv`, `.pdf` (tối đa 25 MB/tệp) | Hỗ trợ tải hàng loạt nhiều tháng cùng lúc |
| **Đầu ra (Drive)** | Kho Google Drive công ty (`Bước 2 - Tải sao kê ngân hàng / Năm YYYY`) | Tệp gốc đã đổi tên chuẩn `<MM>_<MST>_SaoKe_<BankCode>_<AccountNo>_<YYYYMM><ext>` | Gắn `appProperties.thlBankStatement = <MST>-<YYYYMM>-<BankCode>-<AccountNo>` để cập nhật (`PATCH`) tại chỗ, không tạo tệp trùng |
| **Đầu ra (DB)** | SQL Server `HUNG_DB3` (`storage.FileManifests` với `FolderCategory = '02_SaoKeNganHang'`, `audit.StorageLogs`) | Bản ghi manifest & nhật ký lưu trữ | Đồng thời hiển thị trong cả tab Bước 2 và mục **Kho Drive** |

## 3. Hợp đồng API & Phân quyền (`WorkspaceGate`)
- `GET /api/bank/catalog`: Danh mục ngân hàng hỗ trợ (mọi tài khoản đã đăng nhập workspace).
- `GET /api/bank/{taxCode}/statements`: Danh sách tệp sao kê đã lưu trên Drive của MST (quyền đọc Drive hoặc quyền xem nghiệp vụ).
- `GET /api/bank/{taxCode}/statements/overview`: Tổng hợp thẻ tài khoản ngân hàng & đối chiếu số dư (`Đầu kỳ`, `+ Thu`, `- Chi`, `Cuối kỳ tính ra`, `Sao kê thực tế`, `KHỚP`/`LỆCH`) từ PostgreSQL `bank.*`.
- `GET /api/bank/{taxCode}/statements/transactions`: Tra cứu sổ chi tiết giao dịch `bank.bank_transactions` (lọc theo STK, tháng/năm, từ khóa nội dung/đối tác/bút toán).
- `GET /api/bank/{taxCode}/statements/{manifestId}/download`: Tải xuống tệp sao kê gốc từ Drive.
- `POST /api/bank/{taxCode}/statements/inspect`: Phân tích nhận diện ngân hàng / STK / kỳ sao kê trước khi lưu (yêu cầu `DRIVE:WRITE` hoặc `DRIVE:MANAGE`).
- `POST /api/bank/{taxCode}/statements/upload`: Đẩy hàng loạt tệp chuẩn lên Drive + bóc tách ghi PostgreSQL `bank.*` + tự động hợp nhất và đẩy phiên bản mới lên gói đồng bộ `04_GoiDongBo_PGlite/ETax_PGlite_Latest_<MST>.json.gz` (yêu cầu `DRIVE:WRITE` hoặc `DRIVE:MANAGE`).
- `POST /api/bank/{taxCode}/statements/publish-snapshot`: Chủ động đẩy phiên bản dữ liệu `bank.*` mới nhất lên gói đồng bộ Drive.

## 4. Quy tắc an toàn & Tình huống ngoại lệ (Edge Cases)
- **Kiểm tra dung lượng 10 GB:** Luôn gọi `EvaluateQuotaAsync` và lưu quota mới nhất vào `HUNG_DB3`; từ chối ghi (HTTP 409) nếu không đạt ngưỡng `Meets10GbRequirement`.
- **Chống trùng lặp & giữ tệp tay:** Dùng `UpsertManagedFileAsync` theo khóa `appProperties.thlBankStatement` trong đúng thư mục `Năm YYYY` (cache thư mục năm theo phiên tải). Tải lại cùng tháng/ngân hàng/STK sẽ cập nhật đè bản cũ tại chỗ, không ghi đè tệp người dùng tự tải tay.
- **Lệch MST:** Nếu phát hiện `Mã số thuế` trong nội dung Excel khác `taxCode` đang chọn, hệ thống đánh dấu `taxCodeMismatch = true` và hiển thị cảnh báo đỏ ngay trên bảng xem trước.
- **Định dạng cũ / chưa đọc sâu (`.xls`, `.pdf`):** Tự động fallback sang phân tích tên tệp (`T01.2026`, tên ngân hàng, số TK) và gắn độ tin cậy `LOW` để kế toán xác nhận trước khi lưu.

## 5. Bản đồ triển khai (Implementation Map)
- **Backend (`Server/Modules/Bank/`):**
  - [BankStatementContracts.cs](../../../Server/Modules/Bank/Contracts/BankStatementContracts.cs)
  - [BankStatementClassifier.cs](../../../Server/Modules/Bank/Domain/BankStatementClassifier.cs)
  - [BankStatementDriveService.cs](../../../Server/Modules/Bank/Application/BankStatementDriveService.cs)
  - [BankStatementsController.cs](../../../Server/Modules/Bank/Endpoints/BankStatementsController.cs)
  - [BankModule.cs](../../../Server/Modules/Bank/BankModule.cs)
- **Drive & Identity (`Server/Modules/Identity/`):**
  - [AccountingDrive.cs](../../../Server/Modules/Identity/Infrastructure/AccountingDrive.cs) (`EnsureBankStatementsBaseFolderAsync`)
  - [DriveRepository.cs](../../../Server/Modules/Identity/Infrastructure/DriveRepository.cs) (`UpsertManagedDocumentAsync`)
  - [WorkspaceGate.cs](../../../Server/Modules/Identity/Infrastructure/WorkspaceGate.cs) (phân quyền `BankStatements`)
- **Frontend (`Client/`):**
  - [bank-statements-panel.component.ts](../../../Client/src/app/features/bank/bank-statements-panel.component.ts)
  - Tích hợp tab **Sao kê ngân hàng (Bước 2)** trong [etax-workspace.component.html](../../../Client/src/app/features/etax/etax-workspace.component.html) & bộ lọc trong [drive-panel.component.ts](../../../Client/src/app/features/auth/drive-panel.component.ts)
- **Kiểm thử (`Server.Tests/`):**
  - [BankStatementClassifierTests.cs](../../../Server.Tests/BankStatementClassifierTests.cs)
  - [MonthlyInvoiceDriveTests.cs](../../../Server.Tests/MonthlyInvoiceDriveTests.cs)

## 6. Mục tiêu mở rộng v2.0 (Chưa triển khai trong phạm vi Bước 2 lưu kho)
- [ ] Bóc tách từng dòng giao dịch ngân hàng từ Excel lưu vào schema `bank.*` để đối soát công nợ & hạch toán tự động sang Bước 5 / AMIS.
- [ ] Hỗ trợ đọc trực tiếp định dạng `.xls` nhị phân cũ và PDF sao kê có chữ ký số.
