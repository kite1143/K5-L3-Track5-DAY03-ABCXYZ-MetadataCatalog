# Lineage · Doanh thu theo kênh

> Ví dụ hư cấu ở CaseCo. Owner của lineage này là owner của bảng doanh thu theo kênh (ghi trong `README.md`). Vẽ tay ở Lab 3, rồi so với `lineage-tu-dong.md` do `scripts/lineage.py --ghi` sinh ra.

Mọi tên trong sơ đồ phải có một dòng trong catalog (`README.md`).

```mermaid
flowchart LR
    su_kien_ung_dung --> chuyen_di
    chuyen_di --> stg_chuyen_di
    thanh_toan --> stg_thanh_toan
    stg_chuyen_di --> doanh_thu_theo_kenh
    stg_thanh_toan --> doanh_thu_theo_kenh
    doanh_thu_theo_kenh --> dashboard_doanh_thu
    dashboard_doanh_thu --> phan_bo_ngan_sach
```

| Bước | Bộ dữ liệu | Phép biến đổi | Có thể làm đổi con số? | Đổi thì ai phải được báo |
| --- | --- | --- | --- | --- |
| 1 | su_kien_ung_dung | Ghi nhận nhật ký sự kiện đặt, nhận, đón, kết thúc, hủy chuyến từ ứng dụng đặt xe (ngoài SQL) | Có (mất hoặc trễ sự kiện kết thúc/hủy làm sai trạng thái chuyến) | Trưởng khối Vận hành, Steward dữ liệu Vận hành |
| 2 | chuyen_di | Tổng hợp thành 1 dòng/chuyến kèm kênh, đối tác, trạng thái và `gia_cuoc_vnd` (ngoài SQL) | Có (thay đổi quy tắc gán `trang_thai` hoặc mốc `ket_thuc_luc`) | Trưởng khối Vận hành, Giám đốc Tài chính, Trưởng nhóm Phân tích kinh doanh |
| 3 | thanh_toan | Ghi nhận giao dịch thanh toán/hoàn tiền từ hệ thống thanh toán theo `chuyen_id` và `doi_tac_id` (ngoài SQL) | Có (đổi `don_vi` tiền tệ, `so_tien` hoặc chậm cập nhật hoàn tiền) | Giám đốc Tài chính, Trưởng Marketing, Trưởng nhóm Phân tích kinh doanh |
| 4 | stg_chuyen_di | Lọc các chuyến có `trang_thai = 'hoan_thanh'` từ `chuyen_di` | Có (thay đổi điều kiện lọc chuyến hoàn thành làm đổi `so_chuyen`) | Trưởng khối Vận hành, Giám đốc Tài chính, Trưởng nhóm Phân tích kinh doanh |
| 5 | stg_thanh_toan | Lọc giao dịch có `trang_thai = 'thanh_cong'` từ `thanh_toan` | Có (thay đổi trạng thái lọc hoặc thiếu chuẩn hóa `don_vi`) | Giám đốc Tài chính, Trưởng nhóm Phân tích kinh doanh, Trưởng Marketing |
| 6 | doanh_thu_theo_kenh | `LEFT JOIN` `stg_chuyen_di` với `stg_thanh_toan` theo `chuyen_id`, nhóm theo `date(ket_thuc_luc)` và `kenh`, tính `COUNT(*)` và `COALESCE(SUM(t.so_tien), 0)` | Có (`LEFT JOIN` + `COALESCE` tính chuyến chưa thanh toán là 0; cộng thẳng `so_tien` dễ sai khi khác đơn vị tiền) | Giám đốc Tài chính, Trưởng nhóm Phân tích kinh doanh, Trưởng Marketing |
| 7 | dashboard_doanh_thu | Tổng hợp theo tuần (bắt đầu thứ Hai) và kênh, tính `thay_doi_pct` so với tuần trước bằng `LAG` | Có (thay đổi quy tắc cắt tuần hoặc xử lý khi doanh thu tuần trước bằng 0) | Trưởng nhóm Phân tích kinh doanh, Giám đốc Tài chính, Trưởng Marketing |
| 8 | phan_bo_ngan_sach | Lấy tuần gần nhất trên dashboard, tính tỷ trọng doanh thu từng kênh để phân bổ ngân sách quảng cáo | Có (tỷ trọng doanh thu sai kéo theo chia sai ngân sách giữa các kênh) | Trưởng Marketing, Giám đốc Tài chính |

## Phân tích tác động

Nếu `thanh_toan` thay đổi, lệnh `lineage.py --tac-dong thanh_toan` cho thấy bốn bảng bị ảnh hưởng gồm `stg_thanh_toan`, `doanh_thu_theo_kenh`, `dashboard_doanh_thu` và `phan_bo_ngan_sach`.

Người phải được báo trước: Giám đốc Tài chính (owner của `thanh_toan`, `stg_thanh_toan`, `doanh_thu_theo_kenh`), Trưởng khối Tài chính (bên dùng Khối Tài chính), Trưởng nhóm Phân tích kinh doanh (owner của `dashboard_doanh_thu` và đầu mối xây dashboard), và Trưởng Marketing (owner của `phan_bo_ngan_sach` và bên dùng Marketing).

Trong [hợp đồng `chuyen_di`](hop-dong-chuyen-di.md#bên-dùng), Trưởng nhóm Phân tích kinh doanh là đầu mối của bên xây dashboard, còn Trưởng Marketing là đầu mối của bên dùng doanh thu để đề xuất ngân sách. Đối chiếu hai đầu mối này với [owner của các bảng bị ảnh hưởng](README.md) khi nhóm hoàn thiện catalog.

## Kết quả của mảng kỹ thuật

- Pipeline chạy đủ năm bước SQL. Trong hai trường hợp doanh thu giảm khoảng 18%, số chuyến giảm ở một trường hợp và tăng ở trường hợp kia.
- Khi đối chiếu chuyến đi với thanh toán, mỗi chuyến khớp tối đa một dòng thanh toán. Xem số liệu theo từng tuần và từng đơn vị ở [câu 3 của Lab 3](../../ngay-03/lab-catalog.md#câu-hỏi-kỹ-thuật).

## So với lineage tự động

> Sau khi chạy `python3 scripts/lineage.py --ghi`, ghi ít nhất một điểm khác giữa sơ đồ vẽ tay ở trên
> và `lineage-tu-dong.md`, và vì sao công cụ không thấy (hoặc vì sao nhóm vẽ sai).

- **Cạnh ngoài SQL ở đầu vào (`su_kien_ung_dung --> chuyen_di`):** Bản vẽ tay có bước `su_kien_ung_dung --> chuyen_di` (hệ thống ứng dụng đặt xe ghi nhận sự kiện rồi tổng hợp thành bảng `chuyen_di`), còn [lineage-tu-dong.md](lineage-tu-dong.md) chỉ có 6 cạnh bắt đầu từ `chuyen_di --> stg_chuyen_di`. Lý do: `scripts/lineage.py` chỉ phân tích câu lệnh SQL trong `du-lieu/sql/0*.sql` (`01_stg_chuyen_di.sql` đến `05_phan_bo_ngan_sach.sql`), nên không thấy luồng sinh dữ liệu trong ứng dụng trước khi vào bảng `chuyen_di`.
- **Thông tin biến đổi và người nhận cảnh báo:** Bản vẽ tay ghi kèm phép biến đổi có thể làm lệch số (như `LEFT JOIN` + `COALESCE` và thiếu chuẩn hóa `don_vi` ở `doanh_thu_theo_kenh`) và danh sách chức danh phải báo trước, trong khi công cụ tự động chỉ suy ra quan hệ bảng nguồn–đích từ mệnh đề `FROM`/`JOIN`.
