# 01. Kiến trúc hệ thống

**Trạng thái hiện tại:** Đang chuyển đổi từ kiến trúc rời rạc (`v1.0`) sang **Kiến trúc Phân hệ Hợp nhất & Đa Schema (`v2.0` - Đề xuất chốt)**.
> Nguồn [SDR v2.5.0](../99-lich-su/sdr-v2.5.0.md) chỉ dùng làm tư liệu tham khảo lịch sử, không tự động xem là kiến trúc đã nghiệm thu toàn hệ thống.

---

## 1. Bản đồ tài liệu kiến trúc

| Nhóm tài liệu | Đường dẫn | Mục đích |
| :--- | :--- | :--- |
| **Quy ước Phân hệ & DB Schema** | [quy-uoc-phan-he-va-db.md](quy-uoc-phan-he-va-db.md) | Chuẩn hóa tên gọi từ Tài liệu → Code (WPF/Web) → PostgreSQL Schema (thay thế tên `fdi` cũ). |
| **Lịch sử Phiên bản Kiến trúc** | [phien-ban/README.md](phien-ban/README.md) | Lưu trữ kiến trúc theo từng thế hệ (`v1.0`, `v2.0`...) để đối chiếu quá trình tiến hóa hệ thống. |
| **Đề xuất Kiến trúc (RFC)** | [de-xuat/README.md](de-xuat/README.md) | Các phương án kỹ thuật đang thảo luận, đánh giá ưu/nhược điểm trước khi chốt. |
| **Quyết định Kiến trúc (ADR)** | [quyet-dinh/README.md](quyet-dinh/README.md) | Nhật ký các quyết định kỹ thuật đã duyệt (`ADR-001`, `ADR-002`...) và hệ quả đi kèm. |

---

## 2. Tổng quan Hệ sinh thái Mục tiêu (`v2.0`)

```mermaid
flowchart TB
    subgraph EXT["Hệ thống Ngoại vi"]
        GDT["Cổng Tổng cục Thuế<br/>(HĐĐT & Thuế điện tử)"]
        BANK["Ngân hàng eBanking<br/>(File Sao kê Excel/PDF)"]
        MISA["MISA AMIS Kế toán<br/>(Import Excel / Đồng bộ Báo cáo)"]
    end

    subgraph APP["Hệ sinh thái Trợ lý Kế toán THL"]
        WPF["Desktop Suite (WPF .NET 8)<br/>Đồng bộ Cổng Thuế, Tờ khai, Tệp gốc XML/PDF"]
        WEB["Web Portal (Angular + .NET 8 API)<br/>Đối soát Ngân hàng, Hạch toán, Báo cáo & AI"]
        AGENT["Sync Worker / Background Jobs<br/>Lập lịch cào & Kiểm toán tự động"]
    end

    subgraph DATA["Hạ tầng Lưu trữ Hợp nhất"]
        PG[("PostgreSQL Multi-Schema<br/>core | etax | bank | amis | audit | cflow")]
        FS[("Kho Chứng từ Gốc<br/>XML / PDF / Mẫu Word-Excel")]
    end

    GDT <--> WPF
    BANK --> WEB
    WPF <--> PG
    WPF <--> FS
    WEB <--> PG
    WEB <--> FS
    AGENT <--> PG
    WEB --> MISA
    MISA <--> AGENT
```

---

## 3. Nguyên tắc quản lý phiên bản kiến trúc

1. **Tài liệu theo thế hệ (`phien-ban/vX.Y-...`):** Mỗi khi hệ thống thay đổi cấu trúc lớn (ví dụ: tách/gộp Database, tái cấu trúc Desktop WPF thành các Module độc lập), tạo một bản chụp kiến trúc mới trong [`phien-ban/`](phien-ban/README.md) thay vì xóa lịch sử cũ.
2. **Mọi thay đổi lớn đều qua RFC & ADR:**
   - Khi còn đang bàn bạc phương án: viết trong [`de-xuat/`](de-xuat/README.md).
   - Khi đã chốt phương án áp dụng: ghi nhận ngắn gọn vào [`quyet-dinh/`](quyet-dinh/README.md) và cập nhật bản kiến trúc hiện hành.
3. **Đồng bộ với Git Tag:** Khi phát hành mốc sản phẩm lớn, gắn Git Tag (ví dụ `arch-v2.0`, `release-v2.6.0`) trên cả repo tài liệu và repo mã nguồn.
