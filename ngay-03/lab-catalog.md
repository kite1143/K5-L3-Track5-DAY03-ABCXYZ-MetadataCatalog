# Lab 3 · Catalog và lineage cho CaseCo

> Ví dụ hư cấu ở CaseCo. Ghi chép của nhóm trong giờ lab, xuất từ trang lab-ngay-3.html.

**Nhóm:** ABCXYZ
**Ngày:** 02/12/2026

## Phân công

| Mảng | Người làm |
| --- | --- |
| Nghiệp vụ: thuật ngữ, catalog, golden record | PhiHoangNamRaymond (thuật ngữ, hợp đồng); kite1143 (catalog, lineage vẽ tay, golden record) |
| Kỹ thuật: chạy pipeline, lineage tự động, tìm lỗi | SonVinUni |

## Câu hỏi kỹ thuật

1. Kênh nào có một tuần giảm khoảng 18%? Có mấy kênh như vậy?
   - Có hai kênh giảm khoảng 18% so với tuần trước. Kênh `doanh_nghiep` giảm 18,4% ở tuần bắt đầu 16/11/2026, còn `doi_tac` giảm 18,9% ở tuần bắt đầu 23/11/2026.
2. Nếu `thanh_toan` đổi, những bảng nào phía sau bị ảnh hưởng?
   - Kết quả chạy `lineage.py --tac-dong thanh_toan` gồm bốn bảng `stg_thanh_toan`, `doanh_thu_theo_kenh`, `dashboard_doanh_thu` và `phan_bo_ngan_sach`.
3. Mức giảm nào là lỗi dữ liệu, mức nào là dao động thật? Bằng chứng:
   - Kênh `doanh_nghiep` có 172 chuyến trong tuần bắt đầu 16/11/2026, giảm từ 205 chuyến tuần trước. Nếu chỉ tính các chuyến có thanh toán khớp, doanh thu bình quân giảm từ 149.719 xuống 148.509 đồng/chuyến, khoảng 0,8%.
   - Kênh `doi_tac` có 287 dòng thanh toán khớp trong tuần bắt đầu 23/11/2026, gồm 220 dòng `VND` và 67 dòng `nghin_VND`. Cả 275 dòng khớp của tuần trước đều ghi theo `VND`.
   - Để kiểm lại kết quả, ghép `stg_chuyen_di` với `stg_thanh_toan` theo mã chuyến rồi nhóm theo tuần kết thúc chuyến, kênh và đơn vị. Đối chiếu với [SQL tính doanh thu theo kênh](../du-lieu/sql/03_doanh_thu_theo_kenh.sql) và [SQL tổng hợp theo tuần](../du-lieu/sql/04_dashboard_doanh_thu.sql).
4. Ba định nghĩa “chuyến hoàn thành” cho ba con số nào?
   - Trong giai đoạn 02–29/11/2026, pipeline đếm được 5.083 theo định nghĩa A, 4.894 theo định nghĩa B và 5.247 theo định nghĩa C.

## Phiếu chấm của quan sát viên

| Tiêu chí | Điểm | Ghi chú |
| --- | --- | --- |
| Thuật ngữ đủ ba thành phần | | |
| Người duyệt đúng tầng | | |
| Catalog có owner nghiệp vụ | | |
| Lineage và lỗi | | |
| Hợp đồng kiểm tra được | | |
| Tổng | 0/100 | |
