# Hệ sinh thái Trợ lý Kế toán THL (`AMIS-THL_PROJECT`)

Tài liệu quy hoạch kiến trúc, đặc tả tính năng theo phân hệ, chuẩn nghiệp vụ kế toán và giao thức tích hợp cho hệ thống Trợ lý Kế toán THL (`Web Portal` + `Desktop` + `PostgreSQL Multi-Schema`).

- **Repo mã nguồn:** [`thl-consuliting-jsc/amis-accounting-assistant`](https://github.com/thl-consuliting-jsc/amis-accounting-assistant)

---

## Cấu trúc tài liệu

| Mục | Nội dung | Tài liệu |
| :--- | :--- | :--- |
| **01. Kiến trúc** | Phiên bản kiến trúc (`v1.0`, `v2.0`), quy ước phân hệ/DB, đề xuất `RFC` và quyết định `ADR` | [Xem chi tiết](docs/01-kien-truc/README.md) |
| **02. Tính năng** | Đặc tả kỹ thuật các phân hệ `FTR-001` .. `FTR-007` | [Xem chi tiết](docs/02-tinh-nang/README.md) |
| **03. Nghiệp vụ** | Quy tắc hạch toán (`RULE-xxx`), kiểm soát số liệu (`CHK-xxx`), khảo sát nhu cầu | [Xem chi tiết](docs/03-nghiep-vu-ke-toan/README.md) |
| **04. Tích hợp** | Kết nối MISA AMIS, Cổng Tổng cục Thuế (`HĐĐT`, `eTax`) và eBanking | [Xem chi tiết](docs/04-tich-hop/README.md) |
| **05. Quy chuẩn** | Quy ước đặt tên, nhánh Git, quy trình commit và bảo mật dữ liệu | [Xem chi tiết](docs/05-quy-chuan-du-an/README.md) |
| **99. Lịch sử** | Tài liệu đặc tả ban đầu (`SDR v2.5.0`) dùng để đối chiếu | [Xem chi tiết](docs/99-lich-su/README.md) |

---

## Phân hệ & Database Schema (`v2.0`)

Hệ thống tách độc lập theo từng mảng nghiệp vụ, đồng bộ tên gọi từ tài liệu, mã nguồn đến schema PostgreSQL:

| Schema | Phân hệ | Phạm vi chính | Đặc tả |
| :--- | :--- | :--- | :--- |
| `core` | Lõi hệ thống | Quản lý doanh nghiệp (MST), người dùng, phân quyền, chế độ kế toán (`TT133` / `TT200`) | [Kiến trúc v2.0](docs/01-kien-truc/phien-ban/v2.0-kien-truc-phan-he-hop-nhat.md) |
| `etax` | Hóa đơn & Thuế | Đồng bộ HĐĐT mua/bán, tờ khai, thông báo thuế, giấy nộp tiền từ Tổng cục Thuế | [`FTR-002`](docs/02-tinh-nang/hoa-don-dien-tu/README.md), [`FTR-003`](docs/02-tinh-nang/to-khai-thue/README.md) |
| `bank` | Ngân hàng | Đọc sao kê đa ngân hàng, đối chiếu đối tác, xử lý chuyển tiền nội bộ và số dư | [`FTR-001`](docs/02-tinh-nang/ngan-hang-doi-soat/README.md) |
| `amis` | MISA AMIS | Xuất tệp import chuẩn AMIS, đồng bộ danh mục, sổ cái và báo cáo tài chính | [`FTR-004`](docs/02-tinh-nang/dong-bo-bao-cao-amis/README.md) |
| `audit` | Kiểm soát rủi ro | Kiểm tra đối chiếu số liệu, cảnh báo rủi ro MST nhà cung cấp và thiếu chứng từ | [`FTR-005`](docs/02-tinh-nang/kiem-soat-rui-ro/README.md) |
| `cflow` | Dòng tiền & Hợp đồng | Kế hoạch thu chi, luồng duyệt và tự động hóa hợp đồng | [`FTR-006`](docs/02-tinh-nang/ke-hoach-dong-tien-hop-dong/README.md) |
| `portal` | Cổng khách hàng & AI | Tra cứu công nợ, tồn kho và trợ lý hỏi đáp số liệu | [`FTR-007`](docs/02-tinh-nang/cong-khach-hang-ai/README.md) |

---

## Quy trình cập nhật tài liệu

- **Bổ sung nghiệp vụ kế toán:** Tạo issue theo mẫu [Yêu cầu nghiệp vụ](.github/ISSUE_TEMPLATE/yeu-cau-nghiep-vu.md), cập nhật vào mục `03` sau khi được duyệt.
- **Thay đổi kiến trúc / thêm phân hệ:** Tạo [Đề xuất kiến trúc](.github/ISSUE_TEMPLATE/de-xuat-kien-truc.md), bổ sung `RFC` và ghi nhận `ADR` tương ứng.
- **Bảo mật:** Không đưa chứng từ thật, thông tin khách hàng hoặc mật khẩu/token lên kho lưu trữ.
