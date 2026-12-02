# Lineage · Doanh thu theo kênh

> Ví dụ hư cấu ở CaseCo. Owner của lineage này là owner của bảng doanh thu theo kênh (ghi trong `README.md`). Vẽ tay ở Lab 3, rồi so với `lineage-tu-dong.md` do `scripts/lineage.py --ghi` sinh ra.

Mọi tên trong sơ đồ phải có một dòng trong catalog (`README.md`).

```mermaid
flowchart LR
```

| Bước | Bộ dữ liệu | Phép biến đổi | Có thể làm đổi con số? | Đổi thì ai phải được báo |
| --- | --- | --- | --- | --- |

## Phân tích tác động

Nếu `thanh_toan` thay đổi, lệnh `lineage.py --tac-dong thanh_toan` cho thấy bốn bảng bị ảnh hưởng gồm `stg_thanh_toan`, `doanh_thu_theo_kenh`, `dashboard_doanh_thu` và `phan_bo_ngan_sach`.

Người phải được báo trước: (chưa chọn).

Trong [hợp đồng `chuyen_di`](hop-dong-chuyen-di.md#bên-dùng), Trưởng nhóm Phân tích kinh doanh là đầu mối của bên xây dashboard, còn Trưởng Marketing là đầu mối của bên dùng doanh thu để đề xuất ngân sách. Đối chiếu hai đầu mối này với [owner của các bảng bị ảnh hưởng](README.md) khi nhóm hoàn thiện catalog.

## Kết quả của mảng kỹ thuật

- Pipeline chạy đủ năm bước SQL. Trong hai trường hợp doanh thu giảm khoảng 18%, số chuyến giảm ở một trường hợp và tăng ở trường hợp kia.
- Khi đối chiếu chuyến đi với thanh toán, mỗi chuyến khớp tối đa một dòng thanh toán. Xem số liệu theo từng tuần và từng đơn vị ở [câu 3 của Lab 3](../../ngay-03/lab-catalog.md#câu-hỏi-kỹ-thuật).

## So với lineage tự động

> Sau khi chạy `python3 scripts/lineage.py --ghi`, ghi ít nhất một điểm khác giữa sơ đồ vẽ tay ở trên
> và `lineage-tu-dong.md`, và vì sao công cụ không thấy (hoặc vì sao nhóm vẽ sai).

-
