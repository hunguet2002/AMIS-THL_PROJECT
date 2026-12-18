# Hóa đơn điện tử và Bảng kê Mua vào / Bán ra

- **Mã tính năng:** `FTR-002`
- **Phân hệ / DB Schema:** `etax` *(theo quy ước phân hệ THL tại [ADR-001](../../01-kien-truc/quyet-dinh/ADR-001-quy-uoc-phan-he-va-db-schema.md))*
- **Nền tảng hiện có:** Desktop Suite (`WPF .NET` + `PostgreSQL` / `Local JSON`) — Đã hoàn thiện nghiệp vụ lõi, sẵn sàng chuyển dịch lên nền tảng Website THL theo [RFC-001](../../01-kien-truc/de-xuat/RFC-001-kien-truc-website-da-phan-he-va-db.md)
- **Trạng thái kỹ thuật:** `Đã vận hành trên bản WPF` (Đầy đủ đồng bộ cổng Thuế, lập lịch tự động, kiểm tra rủi ro MST và xuất bộ hồ sơ kiểm toán)

**Yêu cầu website đang thiết kế:** kho Drive thuộc tài khoản Google chung của công ty; nhân viên đăng nhập Google riêng, chờ quản trị viên công ty duyệt quyền. Backend dùng tài khoản kho để lưu chứng từ và kiểm tra dung lượng. Chi tiết và các điều kiện chưa triển khai ở [ADR-003](../../01-kien-truc/quyet-dinh/ADR-003-kho-drive-theo-cong-ty.md); không xem luồng WPF hiện tại là đã có phân quyền này.

**CAPTCHA GDT trên website (build kiểm tra 2026-12-09; chưa xác nhận đăng nhập GDT trực tiếp):** Form đồng bộ hóa đơn tải SVG và khóa CAPTCHA từ `GET /api/etax/gdt/captcha`. Trình duyệt vẽ đúng SVG vừa tải thành PNG và gửi ảnh đó tới `POST /api/etax/gdt/captcha/recognize` (`{imageBase64}`); Server chỉ trả `{answer}` hoặc thông báo để nhập tay. Server chạy `CaptchaAi/predict.py` với profile `tct`, dùng RapidOCR tại máy chủ và ngưỡng tin cậy của script; chỉ tự điền chuỗi 6 chữ/số hợp lệ. Người dùng có thể sửa trước khi đăng nhập. Đổi ảnh sẽ xóa mã cũ; phản hồi OCR của ảnh cũ không được điền vào ảnh mới, và mã do người dùng nhập không bị ghi đè. OCR rỗng, thiếu Python/model hoặc lỗi thì nhập tay. Server không lưu ảnh gửi lên hay đáp án; ảnh tạm được xóa sau khi nhận diện. Cấu hình `FDI_CAPTCHA_PYTHON` nếu máy chủ không có Python/RapidOCR trên PATH hoặc gói Python đi kèm. Đây là luồng GDT HĐĐT; CAPTCHA các cổng Tờ khai và Giấy nộp tiền được mô tả riêng tại [FTR-003](../2-to-khai-thue/README.md).

**SCO trên website (kiểm tra build 2026-12-09):** Tác vụ đồng bộ chạy nền nay truyền bộ giải CAPTCHA cho `GdtPortalClient`. Server dựng SVG riêng của nhánh SCO thành PNG bằng SkiaSharp, rồi dùng cùng RapidOCR profile `tct` trước khi gọi `sco-query/invoices/purchase` hoặc `sco-query/invoices/sold`. Nếu OCR không đọc được hoặc cổng từ chối mã, luồng SCO vẫn báo chưa xác nhận đủ hóa đơn; không coi số hóa đơn ở các luồng khác là kết quả đầy đủ. Chưa kiểm thử đồng bộ SCO trực tiếp với cổng GDT sau thay đổi này. Điểm triển khai: `Server/Modules/ETax/FdiSuiteService.cs`, `Server/Modules/ETax/Services/GdtCaptchaOcrService.cs` và `Server/Modules/ETax/Services/GdtPortalClient.cs`; kiểm thử dựng PNG: `Server.Tests/GdtCaptchaOcrServiceTests.cs` (2/2 đạt). Không thay đổi kho dữ liệu.

**Điều phối đồng bộ đa luồng trên Web & Server (kiểm tra build/test 2026-12-14):**
- **Worker Pool song song nhiều công ty:** `FdiSyncSchedulerService` và `FdiSyncJobService` chạy mặc định **4 worker song song** (cấu hình qua `FdiEInvoice:MaxParallelScheduleWorkers` / `MaxParallelManualWorkers`, phạm vi 2–8 luồng) để nhiều doanh nghiệp đồng bộ đồng thời không phải chờ nhau khi một công ty gặp nhánh `SCO` chậm. Bên trong từng lượt quét GDT, `GdtPortalClient` chạy song song 2 luồng hóa đơn thường, 1 luồng `SCO` (tránh tranh chấp CAPTCHA SCO) và 4 luồng tải XML/chi tiết dòng hàng.
- **Khóa điều phối theo từng MST (`FdiCompanySyncGate`):** Ngăn `Lịch tự động / AUTH_RESUME` và `Tác vụ GDT thủ công` bắn đè song song vào cùng một MST gây lỗi `HTTP 429`; các MST khác nhau vẫn chạy song song độc lập. Khi đăng nhập GDT từ hộp thoại đồng bộ thủ công (`suppressAutoResume = true`), hệ thống không tự kích hoạt `AUTH_RESUME` trùng với tác vụ người dùng sắp bấm.
- **Tự động đăng nhập GDT bằng mật khẩu đã lưu + RapidOCR (`TryAutoAcquireGdtTokenAsync`):** Nếu công ty chưa có `SavedToken` hoặc `SavedToken` hết hạn (`HTTP 401`) nhưng đã lưu mật khẩu GDT, worker trên Server tự tải SVG CAPTCHA, giải bằng `GdtCaptchaOcrService` (tối đa 3 lần) để lấy Token mới và chạy tiếp mà không bị `SKIPPED`.
- **Tiến độ thời gian thực & Giao diện Toast nhỏ gọn:** `FdiSyncJobStatus` bổ sung `progressMessage` và số hóa đơn tạm tính theo từng lượt quét; `FdiSyncScheduleController` bổ sung `GET /api/etax/schedules/queue-summary`, `POST /api/etax/companies/{taxCode}/schedule-runs/cancel` và `POST /api/etax/schedules/stop-all`. Trên giao diện Angular (`etax-workspace`), gỡ bỏ các thanh banner lớn đẩy lệch nội dung ở đầu trang; khi đồng bộ chạy nền chỉ hiển thị **Toast nhỏ nổi ở góc dưới bên phải** kèm thanh phần trăm tiến độ (`%`), nút thu gọn thành pill nhỏ và nút Dừng nhanh, còn toàn bộ cảnh báo/chi tiết lỗi được gom vào **tab Lịch đồng bộ** (kèm huy hiệu số lượng cảnh báo trên tab).

**Thêm mới công ty kèm tài khoản HĐĐT & Tờ khai trên website (kiểm tra 2026-12-16):** Áp dụng nguyên tắc *1 tính năng → 1 điểm vào duy nhất*: toàn bộ thao tác xem danh sách, thêm mới và chỉnh sửa công ty/tài khoản cổng Thuế được gom về luồng chính **Cài đặt tài khoản** (`accountsModalOpen`, các vị trí phụ như menu chọn công ty chỉ dẫn vào luồng này; đã bỏ nút `+ Thêm công ty` rời trên thanh đầu trang và nút sửa nhanh trên từng dòng công ty). Tương tự, cấu hình lịch chạy cho 1 hoặc nhiều công ty gom về một nút duy nhất **Cài đặt lịch** (đã bỏ nút `Lịch cho nhiều công ty` trùng lặp) và xuất Excel/hóa đơn gốc gom về **Xuất Excel & HĐ**. Modal Thêm mới công ty (`ETaxWorkspaceComponent`) mở từ **Cài đặt tài khoản** gom 3 khối trong một bước: thông tin doanh nghiệp (`MST`, mô hình `DN`/`CN`, tên công ty kèm tra cứu tự động qua `GET /api/etax/companies/lookup/{taxCode}` dùng `SupplierRiskService.LookupTaxpayerAsync`), tài khoản cổng HĐĐT (`gdtUsername` mặc định theo `MST`, `gdtPassword`) và tài khoản dùng chung SSO Tờ khai / Thuế điện tử & Dịch vụ công (`tdtUsername` mặc định `<MST>-ql` với `DN` hoặc `<MST>` với `CN`, `tdtPassword`, tùy chọn dùng chung mật khẩu và nút lưu kèm mở ngay đồng bộ Hóa đơn hoặc Tờ khai). `POST /api/etax/companies/{taxCode}` và `PUT /api/etax/companies/{taxCode}/credentials` ghi qua `IEInvoiceRepository.UpsertCompanyAsync` (kho PostgreSQL hoặc Local JSON hiện hành), giữ nguyên `CompanyName` cũ khi cập nhật từng phần không truyền tên và tự điền `TdtUsername` theo loại hình khi có `tdtPassword`.

**Điểm triển khai hiện tại:** `Client/src/app/features/etax/etax-workspace.component.ts`, `.html`, `.css` và `etax-api.service.ts` (UI, form thêm công ty đa cổng, khóa phiên ảnh, API); `Server/Modules/ETax/Endpoints/FdiEInvoiceController.cs` và `Server/Modules/ETax/FdiSuiteService.cs` (hợp đồng API công ty, tra cứu MST, kiểm tra PNG); `Server/Modules/ETax/Services/GdtCaptchaOcrService.cs` (chạy Python), `Server/AmisAssistant.Server.csproj` (đóng gói script từ `FdiEInvoiceSuite/FdiEInvoice.Wpf/CaptchaAi/predict.py`); kiểm thử dịch vụ công ty: `Server.Tests/FdiSuiteServiceTests.cs`. Dữ liệu công ty và hóa đơn vẫn do `IEInvoiceRepository` hiện hành ghi; CAPTCHA không tạo bảng hay thay đổi kho dữ liệu. Bản đồ cấu trúc FDI ở dưới là tài liệu quy hoạch cũ và cần đối chiếu với module `ETax` đang chạy.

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
Kết xuất trọn gói theo MST và kỳ chọn, khớp 100% cấu trúc tệp của phần mềm FDI gốc (không sinh file Excel phụ hay file JSON trung gian):
1. **2 tệp Excel Bảng kê Tổng hợp (22 cột chuẩn):** `<MST>_HDCTMuaVao <Từ>_<Đến>.xlsx` và `<MST>_HDCTBanRa <Từ>_<Đến>.xlsx` (tô màu dòng theo mã trạng thái hóa đơn, giữ ô trống cho chiết khấu/phí bằng `0` đúng chuẩn FDI).
2. **2 tệp Excel Chi tiết theo từng dòng sản phẩm (46 cột chuyên sâu):** `Chi_tiet_HD_mua_vao_theo_tung_san_pham_...xlsx` và `Chi_tiet_HD_ban_ra_theo_tung_san_pham_...xlsx` (tách rõ tiền nguyên tệ, tỷ giá, tiền quy đổi VND, chiết khấu dòng, MCCQT, ngày ký số, mã tra cứu, tự xử lý giới hạn 65.530 hyperlink/sheet của Excel và tự động nối ghi chú tham chiếu hóa đơn gốc ngoài kỳ ngay trên dòng hóa đơn thay thế/điều chỉnh).
3. **Kết xuất tức thì từ dữ liệu đã đồng bộ (Offline-ready):** Toàn bộ 4 file Excel cùng bản in HTML/PDF được tạo thẳng từ CSDL & kho XML đã đồng bộ sẵn trên máy chủ mà không gọi lại API cổng Tổng cục Thuế khi tải file (tránh bị kẹt các hóa đơn đặc thù như Xăng dầu không có XML gốc trên cổng GDT).
4. **Bộ thư mục tệp đính kèm theo tùy chọn người dùng (`HTML / XML / PDF`):** Chỉ đóng gói thư mục `purchase/` và `sold/` chứa `.html`, `.xml`, `.pdf` (kèm `0.Tat_ca_hoa_don.pdf`) tương ứng đúng các ô định dạng mà người dùng tích chọn.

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

### Bảng kê Google Drive theo tháng (web main, 2026-12-17)

Sau khi ghi hóa đơn, FdiSuiteService.SyncDetailedAsync gọi MonthlyInvoiceDrive nếu có luồng thành công hoặc có dữ liệu. Từng tháng được đọc lại toàn kỳ từ IEInvoiceRepository theo MST và chiều, xuất bằng FdiExcelExportService. Bước 1 có 1. Hóa đơn đầu ra và 2. Hóa đơn đầu vào. Mỗi chiều có hai XLSX tiền tố MM_, gồm bảng kê và chi tiết sản phẩm, kể cả tháng trống. Khi đồng bộ lại, tìm appProperties.thlMonthly theo MST, năm tháng, chiều, loại rồi cập nhật nội dung cùng ID. Không chỉnh tệp thủ công. Dữ liệu eTax trên server là nguồn để tạo lại báo cáo. Vắng kho hoặc lỗi Drive sẽ cảnh báo, đồng bộ lại kỳ đó để thử lại. Kiểm thử Server.Tests/MonthlyInvoiceDriveTests.cs dùng dữ liệu mẫu và HTTP giả lập. Chỉ áp dụng bản web phát hành, không đổi WPF.

### Kho PostgreSQL cục bộ PGlite v4 trên trình duyệt, DB Master `HUNG_DB4` & đồng bộ Delta đa người dùng (2026-12-18)

- **Kiến trúc `main(server)` (`HUNG_DB4`) → `PGlite` máy khách (`idb://thl-etax-<MST>` ở ổ `C:`):**
  - Trên Server, `SqlMasterSchemaRepository` và `SystemArchitectureRegistry` vận hành CSDL Master **`HUNG_DB4`** lưu danh mục 7 phân hệ ADR-001 (`core`, `etax`, `bank`, `amis`, `audit`, `cflow`, `portal`), 28+ bảng chuẩn và kho kịch bản nâng cấp `meta.ClientSchemaMigrations` (`Schema v4`). Khi `HUNG_DB4` được bổ sung bảng/cột hoặc migration mới, Server tăng `X-Schema-Version` và phát sự kiện SignalR `ArchitectureUpdated`; `ArchitectureSyncService` cùng `PgliteVaultService` tự kéo phần DDL mới (`version > MAX(public.schema_migrations.version)`) và áp dụng trực tiếp vào từng DB `PGlite` đang mở trên ổ `C:` mà không xóa dữ liệu cũ.
  - **Đầy đủ 100% bảng & cột nghiệp vụ `etax` (`Migration v3` — `003_etax_complete_schema_and_fidelity`) + Khung mở rộng đa phân hệ (`Migration v4` — `004_multi_module_extensible_foundation`):**
    - `etax.invoices` (đầy đủ 60+ cột: thông tin người bán/người mua, địa chỉ, STK ngân hàng, chiết khấu, phí, phương thức thanh toán, tham chiếu HĐ gốc, nhóm liên kết, URL/mã tra cứu, trạng thái hoạt động MST NCC, bộ cờ kê khai) + `etax.invoice_items` (đầy đủ 23 cột: tính chất dòng, tỷ lệ/tiền chiết khấu, thuế suất số & chữ, nguyên tệ, tỷ giá, trường mở rộng `ttkhac`/`tthhdtrung`) + `etax.invoice_relation_groups`.
    - `etax.tax_declarations` kèm 2 bảng con quan hệ `etax.tax_notifications` (`ThongBao`) và `etax.tax_attachments` (`ToKhaiAttachment`), `etax.payment_vouchers` (kèm `so_tien_num`, `tai_khoan_ngan_hang`, `ctu_id`, `hinh_thuc_nop`), `etax.suppliers` (kèm tên quốc tế, tên viết tắt, `status_checked`), `etax.sync_histories`, `etax.sync_schedules`, `etax.sync_coverage_ledger`.
    - Khởi tạo sẵn các schema & bảng nền cho các tác vụ mở rộng tiếp theo: `core` (`company_profiles`, `module_states`, `sync_watermarks`, `task_workspaces`), `bank` (`bank_accounts`, `bank_statements`, `bank_transactions`, `reconciliations`), `amis` (`partner_mappings`, `accounting_rules`, `voucher_batches`, `voucher_lines`), `audit` (`risk_rules`, `risk_findings`), `cflow` (`contracts`, `cash_forecasts`), `portal` (`document_requests`, `client_notes`).
- **Hợp đồng API đồng bộ Delta 5 luồng & tự phục hồi (`ETaxClientSyncController` & `ETaxClientSyncService`):**
  - `WorkspaceGate` mở quyền đọc `/api/etax/companies/{taxCode}/client-sync/*` cho thành viên được gán MST có quyền `:VIEW`, và khóa các API quản trị cấu trúc `POST /api/system/architecture/sync-master` / `POST /migrations` chỉ cho `OWNER`. Bên trong `ETaxClientSyncService`, 5 luồng dữ liệu được lọc theo quyền hiệu lực (`EINVOICE:VIEW` cho `invoices` + `suppliers`, `ETAX:VIEW` cho `declarations`, `GNT:VIEW` cho `payment_vouchers`, và `sync_histories` khi có quyền xem).
  - `GET /state`, `GET /manifest`, `GET /packages/{sequenceNumber}`, `GET /bootstrap` và `POST /ack` (kèm báo cáo `clientSchemaVersion` về `HUNG_DB4.meta.ClientNodeTelemetry`): truyền gói nén GZip (`.json.gz`) bảo toàn 100% trường dữ liệu với kiểm tra toàn vẹn SHA-256 (`crypto.subtle.digest`) và vòng đệm 64 gói / công ty (TTL 7 ngày, ACK độc lập từng `actor`).
- **Truy vấn tức thì trên máy khách (`ETaxWorkspaceComponent`):** Các thao tác chuyển tab (`Bán ra`, `Mua vào`, `Chi tiết hóa đơn`, `Kiểm tra nhà cung cấp`, `Tờ khai`, `Giấy nộp tiền`, `Lịch sử đồng bộ`), lọc khoảng ngày, tìm MST đối tác, sắp xếp cột và phân trang chạy trực tiếp trên SQL của `PGlite` (0 HTTP request trong cửa sổ tươi 12 giây).
- **Kiểm chứng (`2026-12-18`):** Đã khởi tạo và xác minh trực tiếp CSDL `HUNG_DB4` trên SQL Server trung tâm; `Client` `npm run build:ci` đạt; kiểm thử `.NET` tại `Server.Tests/ETaxClientSyncServiceTests.cs` và `Server.Tests/WorkspaceGateTests.cs` đạt toàn bộ. Chưa tự động hóa kiểm thử E2E hai trình duyệt WebAssembly chạy song song trên môi trường production.
