# Catalog dữ liệu CaseCo

> Ví dụ hư cấu ở CaseCo. Owner của file này: steward dữ liệu. Bắt đầu ở Lab 3 (Ngày 3), cập nhật suốt khóa.

Catalog trả lời: có dữ liệu gì, ở đâu, của ai, nghĩa là gì. Lineage nằm ở các file `lineage-*.md` cùng thư mục.

Quy tắc, kiểm tra tự động sẽ báo lỗi nếu sai:

- Owner là **một chức danh**, không phải một đơn vị. IT và Data Engineering là custodian, không làm owner.
- Cột “Dữ liệu cá nhân” ghi **Có** hoặc **Không**.
- Mỗi bộ dữ liệu xuất hiện trong một sơ đồ lineage phải có một dòng ở đây.
- Mô tả do AI viết mà chưa ai duyệt: mở đầu bằng `[AI, chưa duyệt]`. Dòng đó chưa được tính là đã có mô tả.

| Bộ dữ liệu | Mô tả | Owner | Steward | Custodian | Dữ liệu cá nhân | CDE | Nguồn tạo ra |
| --- | --- | --- | --- | --- | --- | --- | --- |
| su_kien_ung_dung | Nhật ký các sự kiện từ ứng dụng đặt xe (`dat`, `nhan`, `don`, `ket_thuc`, `huy`) theo mã chuyến và thời điểm | Trưởng khối Vận hành | Steward dữ liệu Vận hành | IT | Không | chuyen_id, loai, luc | Ứng dụng đặt xe |
| chuyen_di | Bảng chuyến đi (mỗi chuyến một dòng), gồm hành khách, tài xế, kênh, đối tác, trạng thái, mốc đặt/kết thúc và giá cước | Trưởng khối Vận hành | Steward dữ liệu Vận hành | Data Engineering | Có | chuyen_id, trang_thai, kenh, ket_thuc_luc, gia_cuoc_vnd | Ứng dụng đặt xe |
| thanh_toan | Giao dịch từ hệ thống thanh toán theo mã chuyến và đối tác, gồm số tiền, đơn vị, trạng thái và mốc thanh toán/hoàn tiền | Giám đốc Tài chính | Steward dữ liệu Tài chính | IT | Không | so_tien, don_vi, trang_thai, thanh_toan_luc | Hệ thống thanh toán |
| stg_chuyen_di | Bảng staging lọc các chuyến có trạng thái `hoan_thanh` từ `chuyen_di` | Trưởng khối Vận hành | Steward dữ liệu Vận hành | Data Engineering | Có | chuyen_id, kenh, ket_thuc_luc, gia_cuoc_vnd | du-lieu/sql/01_stg_chuyen_di.sql |
| stg_thanh_toan | Bảng staging lọc các giao dịch có trạng thái `thanh_cong` từ `thanh_toan` | Giám đốc Tài chính | Steward dữ liệu Tài chính | Data Engineering | Không | chuyen_id, so_tien, don_vi, thanh_toan_luc | du-lieu/sql/02_stg_thanh_toan.sql |
| doanh_thu_theo_kenh | Tổng hợp theo ngày kết thúc chuyến và kênh: số chuyến hoàn thành và tổng `so_tien` thanh toán thành công (`LEFT JOIN`) | Giám đốc Tài chính | Steward dữ liệu Tài chính | Data Engineering | Không | ngay, kenh, so_chuyen, doanh_thu_vnd | du-lieu/sql/03_doanh_thu_theo_kenh.sql |
| dashboard_doanh_thu | Báo cáo doanh thu và số chuyến theo tuần (bắt đầu thứ Hai) và kênh, kèm % thay đổi so với tuần trước | Trưởng nhóm Phân tích kinh doanh | Steward dữ liệu Phân tích kinh doanh | Data Engineering | Không | tuan_bat_dau, kenh, so_chuyen, doanh_thu_vnd, thay_doi_pct | du-lieu/sql/04_dashboard_doanh_thu.sql |
| phan_bo_ngan_sach | Tỷ trọng doanh thu từng kênh trên tuần gần nhất của dashboard để phục vụ phân bổ ngân sách quảng cáo | Trưởng Marketing | Steward dữ liệu Marketing | Data Engineering | Không | kenh, doanh_thu_vnd, ty_le_ngan_sach_pct | du-lieu/sql/05_phan_bo_ngan_sach.sql |
| tai_xe_ung_dung | Hồ sơ tài xế từ ứng dụng tài xế (`tai_xe_id`, `ho_ten`, `sdt`, `bien_so`, `cap_nhat`; có bản ghi trùng đuôi `-B`) | Trưởng khối Vận hành | Steward dữ liệu Vận hành | IT | Có | tai_xe_id, ho_ten, sdt, bien_so | Ứng dụng tài xế |
| tai_xe_ho_so | Hồ sơ pháp lý tài xế do Nhóm Quản lý tài xế lưu (`tai_xe_id`, `ho_ten`, `sdt`, `bien_so`, `cap_nhat`) | Trưởng khối Vận hành | Steward dữ liệu Vận hành | IT | Có | tai_xe_id, ho_ten, sdt, bien_so | Nhóm Quản lý tài xế |
| tai_xe_thanh_toan | Thông tin tài xế trong hệ thống thanh toán (`tai_xe_id`, `ho_ten`, `sdt`, `tai_khoan_nhan_tien`, `cap_nhat`) | Giám đốc Tài chính | Steward dữ liệu Tài chính | IT | Có | tai_xe_id, sdt, tai_khoan_nhan_tien | Hệ thống thanh toán |

Cột CDE: ghi tên các cột là phần tử dữ liệu trọng yếu (sai thì ảnh hưởng lớn, hoặc vào báo cáo quan trọng), ví dụ `gia_cuoc_vnd`.
