# Hệ sinh thái Trợ lý Kế toán THL (`AMIS-THL_PROJECT`)

Kho tài liệu trung tâm quy hoạch **Kiến trúc đa phiên bản**, **Đặc tả tính năng theo phân hệ**, **Kho tri thức nghiệp vụ kế toán** và **Hợp đồng tích hợp** cho hệ sinh thái Trợ lý Kế toán (Desktop WPF + Web Portal + PostgreSQL Multi-Schema).

- **Đặc thù phát triển:** Tri thức nghiệp vụ được tổng hợp và chuẩn hóa dần theo từng đợt làm việc với đội ngũ kế toán; mỗi quy tắc đều gắn trạng thái xác nhận rõ ràng trước khi tự động hóa.
- **Mã nguồn triển khai:** Quản lý tại repo kỹ thuật riêng [`thl-consuliting-jsc/amis-accounting-assistant`](https://github.com/thl-consuliting-jsc/amis-accounting-assistant), ánh xạ 1-1 với bộ mã phân hệ và mã tính năng tại kho tài liệu này.

---

## Bản đồ Kho Tài liệu

| STT | Phân mục | Nội dung trọng tâm |
| :---: | :--- | :--- |
| **01** | [**Kiến trúc hệ thống**](docs/01-kien-truc/README.md) | Kiến trúc theo phiên bản (`v1.0`, `v2.0`), [Quy ước Phân hệ & DB Schema](docs/01-kien-truc/quy-uoc-phan-he-va-db.md) (thay thế định danh `fdi`), [Đề xuất RFC](docs/01-kien-truc/de-xuat/README.md) và [Quyết định ADR](docs/01-kien-truc/quyet-dinh/README.md). |
| **02** | [**Danh mục Tính năng**](docs/02-tinh-nang/README.md) | Đặc tả `FTR-001` .. `FTR-007` chia theo 6 phân hệ nghiệp vụ (`bank`, `etax`, `amis`, `audit`, `cflow`, `portal`) kèm mẫu đặc tả chuẩn. |
| **03** | [**Nghiệp vụ Kế toán**](docs/03-nghiep-vu-ke-toan/README.md) | [Quy trình tiếp nhận từ kế toán](docs/03-nghiep-vu-ke-toan/quy-trinh-tiep-nhan-va-duyet.md), [Quy tắc hạch toán `RULE-xxx`](docs/03-nghiep-vu-ke-toan/danh-muc-quy-tac-hach-toan.md), [Kiểm soát "Số đúng & Số phù hợp" `CHK-xxx`](docs/03-nghiep-vu-ke-toan/bo-tieu-chi-kiem-soat-so-lieu.md) và [Khảo sát nhu cầu](docs/03-nghiep-vu-ke-toan/khao-sat-nhu-cau/README.md). |
| **04** | [**Tích hợp Ngoại vi**](docs/04-tich-hop/README.md) | Hợp đồng dữ liệu với [MISA AMIS](docs/04-tich-hop/misa-amis.md), [Cổng Tổng cục Thuế (HĐĐT & eTax)](docs/04-tich-hop/cong-thue-gdt.md) và [Sao kê Ngân hàng eBanking](docs/04-tich-hop/ngan-hang-ebanking.md). |
| **05** | [**Quy chuẩn Dự án & Git**](docs/05-quy-chuan-du-an/README.md) | Hệ thống mã định danh xuyên suốt, chiến lược nhánh Git, quy ước Commit/Tag và quy tắc bảo mật dữ liệu công khai. |
| **99** | [**Tài liệu Lịch sử**](docs/99-lich-su/README.md) | Lưu trữ nguyên trạng bản đặc tả ban đầu ([SDR v2.5.0](docs/99-lich-su/sdr-v2.5.0.md) và bảng tính gốc) làm tư liệu đối chiếu. |

---

## Tổng quan Phân hệ & Database Schema (`v2.0`)

Hệ thống phân tách ranh giới nghiệp vụ nhất quán từ Tài liệu → Module mã nguồn (`.NET / WPF / Angular`) → PostgreSQL Schema:

- **`core`**: Quản lý đa doanh nghiệp (MST), người dùng, phân quyền, cấu hình chế độ kế toán (`TT133` / `TT200`).
- **`etax`**: Đồng bộ Hóa đơn điện tử ([`FTR-002`](docs/02-tinh-nang/hoa-don-dien-tu/README.md)) và Tờ khai / Thông báo thuế ([`FTR-003`](docs/02-tinh-nang/to-khai-thue/README.md)) từ cổng Tổng cục Thuế *(thay thế hoàn toàn tên/schema `fdi` cũ)*.
- **`bank`**: Đọc sao kê đa ngân hàng, khớp đối tác, gộp chuyển tiền nội bộ và chốt đối soát số dư ([`FTR-001`](docs/02-tinh-nang/ngan-hang-doi-soat/README.md)).
- **`amis`**: Xuất bộ tệp chuẩn Import MISA AMIS và đồng bộ ngược danh mục, sổ cái, báo cáo tài chính ([`FTR-004`](docs/02-tinh-nang/dong-bo-bao-cao-amis/README.md)).
- **`audit`**: Kiểm soát tự động "Số đúng & Số phù hợp", cảnh báo rủi ro thuế và thiếu hồ sơ chứng từ ([`FTR-005`](docs/02-tinh-nang/kiem-soat-rui-ro/README.md)).
- **`cflow`** & **`portal`**: Kế hoạch dòng tiền, tự động hóa hợp đồng ([`FTR-006`](docs/02-tinh-nang/ke-hoach-dong-tien-hop-dong/README.md)), cổng khách hàng và Trợ lý AI ([`FTR-007`](docs/02-tinh-nang/cong-khach-hang-ai/README.md)).

---

## Quy tắc đóng góp nhanh

1. **Tiếp nhận nghiệp vụ mới từ Kế toán:** Tạo Issue bằng mẫu [Yêu cầu nghiệp vụ kế toán](.github/ISSUE_TEMPLATE/yeu-cau-nghiep-vu.md). Chỉ chuyển quy tắc sang trạng thái `Đã xác nhận` sau khi người phụ trách nghiệp vụ duyệt.
2. **Đề xuất thay đổi kiến trúc / thêm phân hệ:** Tạo [Issue Kiến trúc](.github/ISSUE_TEMPLATE/de-xuat-kien-truc.md), viết đề xuất trong [`docs/01-kien-truc/de-xuat/`](docs/01-kien-truc/de-xuat/README.md) và ghi nhận quyết định vào [`ADR`](docs/01-kien-truc/quyet-dinh/README.md).
3. **An toàn thông tin (Repo công khai):** Chỉ đưa quy tắc và ví dụ đã ẩn danh lên Git. Tuyệt đối không đưa chứng từ thật, thông tin khách hàng hoặc thông tin đăng nhập lên kho lưu trữ này.
