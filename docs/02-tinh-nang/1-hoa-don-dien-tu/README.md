# Hóa đơn điện tử và Bảng kê Mua vào / Bán ra

- **Mã tính năng:** `FTR-002`
- **Phân hệ / DB Schema:** `etax` *(theo quy ước phân hệ THL tại [ADR-001](../../01-kien-truc/quyet-dinh/ADR-001-quy-uoc-phan-he-va-db-schema.md))*
- **Nền tảng hiện có:** Desktop Suite (`WPF .NET` + `PostgreSQL` / `Local JSON`) — Đã hoàn thiện nghiệp vụ lõi, sẵn sàng chuyển dịch lên nền tảng Website THL theo [RFC-001](../../01-kien-truc/de-xuat/RFC-001-kien-truc-website-da-phan-he-va-db.md)
- **Trạng thái kỹ thuật:** `Đã vận hành trên bản WPF` (Đầy đủ đồng bộ cổng Thuế, lập lịch tự động, kiểm tra rủi ro MST và xuất bộ hồ sơ kiểm toán)

**Yêu cầu website đang thiết kế:** kho Drive thuộc tài khoản Google chung của công ty; nhân viên đăng nhập Google riêng, chờ quản trị viên công ty duyệt quyền. Backend dùng tài khoản kho để lưu chứng từ và kiểm tra dung lượng. Chi tiết và các điều kiện chưa triển khai ở [ADR-003](../../01-kien-truc/quyet-dinh/ADR-003-kho-drive-theo-cong-ty.md); không xem luồng WPF hiện tại là đã có phân quyền này.

**CAPTCHA GDT trên website (build kiểm tra 2026-12-09; chưa xác nhận đăng nhập GDT trực tiếp):** Form đồng bộ hóa đơn tải SVG và khóa CAPTCHA từ `GET /api/etax/gdt/captcha`. Trình duyệt vẽ đúng SVG vừa tải thành PNG và gửi ảnh đó tới `POST /api/etax/gdt/captcha/recognize` (`{imageBase64}`); Server chỉ trả `{answer}` hoặc thông báo để nhập tay. Server chạy `CaptchaAi/predict.py` với profile `tct`, dùng RapidOCR tại máy chủ và ngưỡng tin cậy của script; chỉ tự điền chuỗi 6 chữ/số hợp lệ. Người dùng có thể sửa trước khi đăng nhập. Đổi ảnh sẽ xóa mã cũ; phản hồi OCR của ảnh cũ không được điền vào ảnh mới, và mã do người dùng nhập không bị ghi đè. OCR rỗng, thiếu Python/model hoặc lỗi thì nhập tay. Server không lưu ảnh gửi lên hay đáp án; ảnh tạm được xóa sau khi nhận diện. Cấu hình `FDI_CAPTCHA_PYTHON` nếu máy chủ không có Python/RapidOCR trên PATH hoặc gói Python đi kèm. Đây là luồng GDT HĐĐT; CAPTCHA cổng Thuế điện tử/Dịch vụ công chưa nối OCR trên website.

**SCO trên website (kiểm tra build 2026-12-09):** Tác vụ đồng bộ chạy nền nay truyền bộ giải CAPTCHA cho `GdtPortalClient`. Server dựng SVG riêng của nhánh SCO thành PNG bằng SkiaSharp, rồi dùng cùng RapidOCR profile `tct` trước khi gọi `sco-query/invoices/purchase` hoặc `sco-query/invoices/sold`. Nếu OCR không đọc được hoặc cổng từ chối mã, luồng SCO vẫn báo chưa xác nhận đủ hóa đơn; không coi số hóa đơn ở các luồng khác là kết quả đầy đủ. Chưa kiểm thử đồng bộ SCO trực tiếp với cổng GDT sau thay đổi này. Điểm triển khai: `Server/Modules/ETax/FdiSuiteService.cs`, `Server/Modules/ETax/Services/GdtCaptchaOcrService.cs` và `Server/Modules/ETax/Services/GdtPortalClient.cs`; kiểm thử dựng PNG: `Server.Tests/GdtCaptchaOcrServiceTests.cs` (2/2 đạt). Không thay đổi kho dữ liệu.

**Điểm triển khai hiện tại:** `Client/src/app/features/etax/etax-workspace.component.ts` và `etax-api.service.ts` (UI, khóa phiên ảnh, API); `Server/Modules/ETax/Endpoints/FdiEInvoiceController.cs` (hợp đồng API, kiểm tra PNG); `Server/Modules/ETax/Services/GdtCaptchaOcrService.cs` (chạy Python), `Server/AmisAssistant.Server.csproj` (đóng gói script từ `FdiEInvoiceSuite/FdiEInvoice.Wpf/CaptchaAi/predict.py`). Dữ liệu hóa đơn vẫn do `IEInvoiceRepository` hiện hành ghi; CAPTCHA không tạo bảng hay thay đổi kho dữ liệu. Bản đồ cấu trúc FDI ở dưới là tài liệu quy hoạch cũ và cần đối chiếu với module `ETax` đang chạy.

**Bản đồ cấu trúc đã dựng (chưa nối vào runtime):**
- Server: `Server/Modules/FdiEInvoice/Contracts/CompanyVaultContracts.cs` định nghĩa thành viên, vai trò, quyết định quyền, kho công ty và mục lục gói.
- Web Client: `Client/src/app/features/fdi-einvoice/storage/company-vault.models.ts` định nghĩa dữ liệu tương ứng cho giao diện.
- Luồng FDI hiện hành vẫn dùng `Server/Modules/FdiEInvoice/FdiEInvoiceModule.cs` và giao diện `Client/src/app/features/fdi-einvoice/`; chưa chuyển sang OAuth, Drive hoặc PGlite.

Các hợp đồng mới là khung triển khai theo ADR-003, chưa chứng minh tính năng đăng nhập, phê duyệt hay đồng bộ đã hoạt động. Cập nhật bản đồ này khi adapter và kiểm thử được bổ sung.

---

## 1. Mục tiêu & Bài toán nghiệp vụ
Tự động hóa trọn quy trình thu thập, bóc tách, kiểm tra tính hợp lệ và kết xuất bảng kê Hóa đơn điện tử trực tiếp từ cổng Tổng cục Thuế (`hoadondientu.gdt.gov.vn`) cho nhiều doanh nghiệp cùng lúc, bao gồm cả dữ liệu chi tiết từng dòng hàng hóa, tệp pháp lý `.xml` gốc và bản thể hiện `.pdf/.html`.

---

## 2. Đầu vào & Đầu ra hiện có

| Chiều dữ liệu | Nguồn / Đích | Định dạng kỹ thuật | Ghi chú vận hành |
| :--- | :--- | :--- | :--- |
| **Đầu vào** | • API Cổng HĐĐT Tổng cục Thuế (`hoadondientu.gdt.gov.vn/api`)<br>• Cổng tra cứu NNT (`tracuunnt.gdt.gov.vn`)<br>• Tệp hóa đơn ngoại tuyến tải sẵn | REST JSON, Captcha SVG/Ảnh, gói `.zip`, tệp `.xml` chữ ký số | Hỗ trợ đồng bộ trực tuyến theo MST/khoảng ngày hoặc Import lô tệp `.xml/.zip`. |
| **Đầu ra** | • Cơ sở dữ liệu PostgreSQL (hoặc Snapshot JSON cục bộ)<br>• Bộ 4 tệp Excel Tổng hợp & Chi tiết dòng hàng (`ClosedXML`)<br>• Kho chứng từ gốc `.xml`, bản xem `.html` và bản in `.pdf` | Bảng dữ liệu quan hệ + `JSONB`, `.xlsx`, `.xml`, `.html`, `.pdf` | Tự động tô màu trạng thái hóa đơn, gắn link mở tệp gốc và tách riêng hóa đơn liên quan ngoài kỳ. |

---

## 3. Các khối chức năng & Yếu tố kỹ thuật đang có trên ứng dụng WPF

### 3.1. Quản lý Đa doanh nghiệp & Bảo mật thông tin đăng nhập
- Quản lý danh mục nhiều doanh nghiệp theo Mã số thuế (`taxCode`), phân loại mô hình Doanh nghiệp (`DN`) và Hộ kinh doanh (`HKD`), lưu thư mục kết xuất mặc định riêng cho từng đơn vị.
- Lưu trữ tài khoản cổng HĐĐT, cổng Thuế điện tử và `Bearer Token` phiên làm việc; mật khẩu lưu tại máy trạm được mã hóa bằng **Windows DPAPI** (`ProtectedData` khóa theo tài khoản hệ điều hành).

### 3.2. Đồng bộ Cổng HĐĐT Tổng cục Thuế (4 luồng hóa đơn + AI giải Captcha)
- **Xác thực & Giải Captcha:** Tự động tải Captcha SVG từ cổng Thuế, dựng ảnh bitmap và tích hợp dịch vụ **nhận diện Captcha tự động bằng mô hình Python OCR/AI nội bộ** (kèm công cụ gán nhãn huấn luyện tập mẫu và chế độ nhập tay dự phòng).
- **Đồng bộ 4 luồng hóa đơn độc lập:**
  1. Hóa đơn Mua vào thông thường (`PURCHASE_REGULAR`).
  2. Hóa đơn Mua vào khởi tạo từ máy tính tiền (`PURCHASE_SCO` — tự xử lý phiên Captcha riêng của luồng máy tính tiền).
  3. Hóa đơn Bán ra thông thường (`SOLD_REGULAR`).
  4. Hóa đơn Bán ra khởi tạo từ máy tính tiền (`SOLD_SCO`).
  *(Hệ thống dùng chung nhân lập lịch với 3 luồng Thuế ở `FTR-003`: Tờ khai Dịch vụ công, Tờ khai Thuế điện tử và Giấy nộp tiền NSNN, tạo thành bộ độ phủ 7 luồng dữ liệu).*
- **Kiểm soát tải đa luồng (`Concurrency & Rate Control`):** Giới hạn số luồng gọi song song theo từng tác vụ (4 luồng danh sách, 10 luồng chi tiết & tải XML, 3 luồng khôi phục XML khuyết) và tự động tạm dừng theo `Retry-After` khi cổng Thuế giới hạn truy cập.

### 3.3. Lập lịch Đồng bộ Tự động & Thuật toán Bù khuyết (`SyncPlanner`)
- **Cấu hình lịch chạy ngầm:** Đặt lịch tự động theo khung giờ hàng ngày (`TimeSlots`) hoặc ngày trong tuần, hỗ trợ tự chạy bù khi mở máy (`CatchUpOnStartup`) và tự chạy tiếp ngay khi cấp lại phiên đăng nhập (`AutoResumeOnLogin`).
- **Quy hoạch khoảng ngày thông minh:**
  - Chia pha đồng bộ: nạp nhanh kỳ gần nhất để kế toán làm việc ngay (`FAST_READY`) rồi mới tải lùi lịch sử (`BACKFILL` theo Quý hiện tại / Đầu năm tài chính / 2 năm).
  - Tự phát hiện các ngày bị hụt dữ liệu (`MISSING_GAP`) và quét gối đầu số ngày cấu hình (`OverlapDays`) để kịp thời cập nhật các hóa đơn cũ vừa bị hủy hoặc bị thay thế.
  - Tự nhận diện **mùa cao điểm thuế** (ngày 15–22 hàng tháng và cuối quý) để tăng tần suất quét; phân loại lỗi `NEED_REAUTH` (hết hạn token) với lỗi mạng tạm thời `TRANSIENT` (tự thử lại theo chu kỳ `5 → 15 → 45 → 120 phút`).

### 3.4. Máy trạng thái Vòng đời Hóa đơn & Cờ Kiểm soát Kê khai (`InvoiceStateMachine`)
- Quản lý chuẩn 6 trạng thái hóa đơn (`tthai`): `1` (Hóa đơn mới), `2` (Hóa đơn thay thế), `3` (Hóa đơn điều chỉnh), `4` (Đã bị thay thế), `5` (Đã bị điều chỉnh), `6` (Đã bị hủy).
- **Tự động ghép nhóm hóa đơn gốc – thay thế – điều chỉnh (`RelativeInvoiceGroup`):** Khi gặp hóa đơn thay thế/điều chỉnh (`tthai = 2, 3`) có tham chiếu số hóa đơn gốc (`shdgoc`, `khhdgoc`, `khmshdgoc`), hệ thống tự động liên kết với hóa đơn gốc, chuyển hóa đơn bị thay thế sang trạng thái `4` và bật cờ **`isNotForDeclaration = true`** để không cộng trùng doanh số/thuế.
- **Bộ cờ kiểm soát nghiệp vụ trên từng hóa đơn:** Từ chối kê khai (`isTuChoiKeKhai`), Không đủ điều kiện khấu trừ (`isKhongDuDieuKienKhauTru`), Hóa đơn lỗi (`isErrorInvoice`), và cờ xử lý chiết khấu/thay thế đặc thù cho Hộ kinh doanh (`hkdDiscountHandled`, `hkdReplacementAction`).

### 3.5. Kiểm tra Trạng thái Hoạt động & Rủi ro MST Nhà cung cấp (`SupplierRiskService`)
- Tự động trích xuất danh sách MST người bán từ hóa đơn mua vào và tra cứu hàng loạt trên cổng `tracuunnt.gdt.gov.vn` (hỗ trợ quét bù MST mới `Missing` hoặc làm mới toàn bộ `All`, tích hợp giải Captcha tự động).
- Đối chiếu và gắn trực tiếp trạng thái hoạt động của người nộp thuế (`trangThaiHoatDongNNT`: *Đang hoạt động*, *Ngừng hoạt động*, *Không hoạt động tại địa chỉ đăng ký*...) lên từng hóa đơn để cảnh báo rủi ro thuế ngay trước khi kê khai.

### 3.6. Quản lý Chứng từ Gốc & Dựng Bản thể hiện (`XML / HTML / PDF`)
- Bóc tách sâu tệp `.xml` gốc (`XmlInvoiceParser`): lấy đầy đủ thông tin chữ ký số người bán/CQT (`SigningTime`), đơn vị tiền tệ, tỷ giá (`ExchangeRate`), bảng tổng hợp theo từng mức thuế suất (`thttltsuat`) và các trường mở rộng (`ttkhac`, `cttkhac`).
- Theo dõi và tải khôi phục riêng các hóa đơn bị thiếu tệp XML gốc trên cổng Thuế (`XmlAvailabilityStore`).
- Hiển thị bản xem trước hóa đơn theo **2 mẫu giao diện HTML** (Mẫu chuẩn THL và Mẫu giao diện cổng Tổng cục Thuế), hỗ trợ kết xuất hàng loạt ra `.html` và `.pdf` (`PdfSharpCore`).

### 3.7. Đường ống Kết xuất Bộ Hồ sơ Excel & Chứng từ (`ExportPipelineService`)
Kết xuất trọn gói theo MST và kỳ chọn với thanh tiến trình thời gian thực:
1. **2 tệp Excel Bảng kê Tổng hợp (22 cột chuẩn):** `<MST>_HDCTMuaVao_<Từ>_<Đến>.xlsx` và `<MST>_HDCTBanRa_<Từ>_<Đến>.xlsx` (tô màu dòng theo mã trạng thái hóa đơn, gắn Hyperlink mở trực tiếp tệp gốc, tự xử lý giới hạn 65.530 hyperlink/sheet của Excel).
2. **2 tệp Excel Chi tiết theo từng dòng sản phẩm (46 cột chuyên sâu):** `Chi_tiet_HD_mua_vao_theo_tung_san_pham_...xlsx` và `Chi_tiet_HD_ban_ra_theo_tung_san_pham_...xlsx` (tách rõ tiền nguyên tệ, tỷ giá, tiền quy đổi VND, chiết khấu dòng, MCCQT, ngày ký số, mã tra cứu và cột ghi chú cảnh báo các trường hợp đặc biệt cho kế toán).
3. **Tệp Excel Hóa đơn liên quan ngoài kỳ:** Tự động xuất riêng danh sách các hóa đơn gốc ở kỳ trước có liên kết điều chỉnh/thay thế với hóa đơn phát sinh trong kỳ đang xuất.
4. **Bộ thư mục tệp đính kèm:** Sắp xếp đồng bộ `.xml`, `.html`, `.pdf` theo cấu trúc thư mục MST doanh nghiệp.

### 3.8. Hạ tầng Lưu trữ Kép & Công cụ Đối chiếu Toàn vẹn (`ParityBot`)
- **Đa chế độ lưu trữ (`IEInvoiceRepository`):** Hỗ trợ chạy trên **PostgreSQL** (`Dapper` + `Npgsql`, có tích hợp sẵn `PortablePostgresRuntime` tự khởi tạo DB cục bộ không cần cài đặt ngoài) hoặc chế độ **Local JSON** kèm đóng gói di động (`PortableSnapshotService`).
- **Kiểm tra đối xứng dữ liệu (`ParityBot` & `DataOverview`):** Tự động đối chiếu số lượng hóa đơn, dòng hàng, tổng tiền và bản đồ độ phủ dữ liệu theo từng ngày/tháng giữa các kho lưu trữ để phát hiện sai lệch.

---

## 4. Cấu trúc Bảng dữ liệu thực tế đang vận hành (Ánh xạ sang Schema `etax.*`)

| Bảng hiện tại trên WPF | Bảng chuẩn hóa (`etax.*` / `core.*`) | Nội dung lưu trữ chính |
| :--- | :--- | :--- |
| `CompanyAccount` | `core.company_portal_accounts` | MST, tên công ty, loại hình (`DN`/`HKD`), tài khoản cổng HĐĐT & Thuế ĐT, token phiên, thư mục xuất. |
| `Invoice` | `etax.invoices` | Đầu phiếu hóa đơn mua/bán, ký hiệu, số HĐ, ngày lập, ngày ký, tiền chưa thuế/thuế/chiết khấu/phí/tổng tiền, tỷ giá, 6 trạng thái `tthai`, cờ kê khai, các cột mở rộng `JSONB`. |
| `HdHhdVu` | `etax.invoice_items` | Dòng hàng hóa dịch vụ chi tiết: mã VT, tên hàng, ĐVT, số lượng, đơn giá, tỷ lệ & tiền chiết khấu, thuế suất, thành tiền, tính chất dòng hàng. |
| `RelativeInvoiceGroup` | `etax.invoice_relation_groups` | Nhóm liên kết chuỗi hóa đơn gốc ↔ hóa đơn điều chỉnh / thay thế xuyên kỳ. |
| `NhaCungCap` | `etax.supplier_tax_statuses` | Danh mục MST đối tác, tên quốc tế/viết tắt, địa chỉ, trạng thái hoạt động tra cứu từ Tổng cục Thuế. |
| `SyncSchedule` & `SyncHistory` | `etax.sync_schedules` & `etax.sync_histories` | Cấu hình lịch đồng bộ tự động 7 luồng, độ phủ từng luồng và nhật ký kết quả từng phiên chạy. |

---

## 5. Định hướng kế thừa khi chuyển lên Website THL (theo `RFC-001`)
- **Giữ nguyên 100% thư viện nghiệp vụ lõi (`.NET Core Services`):** Tái sử dụng toàn bộ `GdtPortalClient`, `XmlInvoiceParser`, `InvoiceStateMachine`, `SyncPlanner`, `SupplierRiskService` và `ExportPipelineService` đưa lên cụm `TaxSyncWorker` của Backend `.NET 10`.
- **Chuyển tầng lưu trữ sang mô hình Web-First:** Giữ nguyên cấu trúc bảng PostgreSQL trên `PGlite (OPFS)` tại trình duyệt máy khách để lọc/tra cứu tức thì, còn tệp `.xml/.pdf/.xlsx` nặng được Worker đẩy thẳng về Google Drive doanh nghiệp và thư mục `Documents\TroLyKeToan_THL\<MST>\`.
