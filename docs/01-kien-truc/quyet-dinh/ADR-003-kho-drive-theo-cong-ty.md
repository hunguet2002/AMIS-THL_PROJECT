# ADR-003: Kho Google Drive do công ty sở hữu và cấp quyền trong ứng dụng

- **Trạng thái:** Định hướng sản phẩm đã chọn; chưa triển khai OAuth và phân quyền.
- **Ngày:** 2026-12-09
- **Liên quan:** Kiến trúc website v2.0, `FTR-002`.

## Bối cảnh

Mỗi công ty có một tài khoản Google làm chủ kho chứng từ. Nhân viên dùng tài khoản Google cá nhân để vào website. Nhiều nhân viên của cùng công ty phải xem dữ liệu theo quyền do quản trị viên công ty phê duyệt. Điều kiện dung lượng dự kiến là kho còn ít nhất 10 GB trống; cần xác nhận ngưỡng này với chủ sản phẩm trước khi chặn người dùng thật.

## Quyết định

1. Tách **đăng nhập nhân viên** khỏi **ủy quyền Drive của tài khoản kho công ty**. Backend xác minh Google ID token và lưu `sub` làm định danh ổn định; email chỉ để hiển thị và gửi lời mời.
2. Tài khoản kho công ty liên kết Google Drive với ứng dụng bằng OAuth `drive.file` và quyền offline cho tác vụ nền. Chỉ backend/worker giữ refresh token đã mã hóa; nhân viên không nhận mật khẩu hoặc token của tài khoản kho. Dùng thư mục thuộc không gian `drive`, không dùng `appDataFolder` cho kho cần nhiều người truy cập.
3. Chủ tài khoản kho đăng nhập Google để liên kết công ty và trở thành quản trị viên đầu tiên. Người dùng được mời vào công ty với trạng thái `PENDING`. Chủ kho hoặc quản trị viên được chủ kho ủy quyền phê duyệt từng người, gán vai trò, giới hạn số ghế nếu công ty cấu hình, và có thể thu hồi. Chỉ sau khi được duyệt, API mới cho truy cập dữ liệu công ty; mọi yêu cầu và tác vụ nền kiểm tra `CompanyId` từ quyền đã xác thực. Ghi nhật ký người duyệt, thời điểm và thao tác dữ liệu.
4. Kiểm tra quota trên **tài khoản sở hữu kho**, khi kết nối Drive và trước các đợt tải lớn. Đề xuất tính dung lượng trống bằng `storageQuota.limit - storageQuota.usage`; nếu quota là loại dùng chung tổ chức hoặc không có `limit`, không kết luận đủ 10 GB chỉ từ số liệu đó. Hiển thị trạng thái cần xác minh hoặc xử lý theo chính sách được duyệt.
5. PGlite/OPFS trên trình duyệt là bản đọc theo người dùng và công ty. Thu hồi quyền phải chặn tải mới và xóa/khóa cache của phiên khi ứng dụng nhận biết; không xem cache ở trình duyệt là cơ chế bảo mật duy nhất. Mục lục gói và quyền nằm ở DB trung tâm; Drive giữ gói và chứng từ gốc.

## Luồng chính

`Chủ mail kho liên kết công ty → kiểm tra quota → mời nhân viên → nhân viên đăng nhập Google → chủ kho hoặc người được ủy quyền duyệt → backend cấp quyền công ty → tải dữ liệu được phép → PGlite lưu bản đọc`.

## Điều kiện trước khi bật cho khách hàng

- Có Google Cloud OAuth client, redirect URI và consent screen; bí mật không nằm trong Git.
- Có xác thực backend, phân quyền theo công ty, mã hóa refresh token và nhật ký phê duyệt.
- Có thử nghiệm thu hồi quyền, nhiều công ty trên cùng trình duyệt, mất kết nối Drive, hết quota, khôi phục dữ liệu và đối chiếu bản PGlite với gói Drive.

## Nguồn kỹ thuật

- [Google OpenID Connect: dùng `sub` làm định danh](https://developers.google.com/identity/openid-connect/openid-connect)
- [OAuth web server và offline access](https://developers.google.com/identity/protocols/oauth2/web-server)
- [Drive `about.get` và storage quota](https://developers.google.com/workspace/drive/api/reference/rest/v3/about)
- [Drive `appDataFolder` không chia sẻ được](https://developers.google.com/workspace/drive/api/guides/appdata)
