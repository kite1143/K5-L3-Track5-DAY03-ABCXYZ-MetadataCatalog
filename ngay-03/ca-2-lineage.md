# Kiểm tra nhanh · Ca 2 · Citigroup (7/2024)

> Không chấm điểm. Nhóm điền trong 5 phút tổng kết sau Ca 2, đẩy lên fork cùng bài lab.
> Đọc trước `docs/ho-so-ca/citigroup-lineage.md`.

**Nhóm:** ABCXYZ
**Vai trong ca này:** trưởng nhóm: kite1143 · thư ký: SonVinUni · người trình bày: SonVinUni · người phản biện: PhiHoangNamRaymond

## 1. Catalog khác lineage ở đâu?

> Mỗi thứ trả lời câu hỏi gì? Một câu cho mỗi thứ.

- Catalog: Trả lời có dữ liệu gì, ở đâu, của ai (`Owner`, `Steward`, `Custodian`), có dữ liệu cá nhân không và nghĩa của từng cột trọng yếu là gì.
- Lineage: Trả lời dữ liệu đi qua những bước nào, biến đổi ra sao, bước nào làm đổi con số và ai chịu ảnh hưởng khi nguồn đổi.

## 2. Chọn phạm vi

> Nhóm chọn hướng A (từ dưới lên), B (từ trên xuống, bắt đầu từ dữ liệu trọng yếu) hay
> C (kiểm soát bù trước)? Bắt đầu với bao nhiêu phần tử dữ liệu trọng yếu, và là những cái nào?

- Nhóm chọn **Hướng B (từ trên xuống)** bắt đầu từ các báo cáo trọng yếu (`dashboard_doanh_thu`, `phan_bo_ngan_sach`) với các CDE chính gồm `chuyen_id`, `kenh`, `trang_thai`, `ket_thuc_luc`, `so_tien`, `don_vi`, `doanh_thu_vnd` và `ty_le_ngan_sach_pct`.

## 3. Ai sở hữu lineage?

> Chức danh chịu trách nhiệm khi lineage sai hoặc lỗi thời.

- Với lineage doanh thu theo kênh: **Giám đốc Tài chính** (owner của bảng đầu ra `doanh_thu_theo_kenh`; liên khối dùng chung báo cáo do **Chủ tịch hội đồng dữ liệu** điều phối, còn Data Engineering là custodian vận hành pipeline).

## 4. Áp vào CaseCo: lineage doanh thu theo kênh

> Năm bước từ nguồn tới con số trên dashboard. Đánh dấu bước làm thay đổi con số và
> ghi ai cần được báo khi bước đó đổi.

| # | Bước | Đổi con số? | Báo cho ai |
| --- | --- | --- | --- |
| 1 | Nhật ký sự kiện ứng dụng (`su_kien_ung_dung`) ghi nhận đặt/nhận/đón/kết thúc/hủy | Có (mất/trễ sự kiện kết thúc làm sai trạng thái) | Trưởng khối Vận hành, Steward dữ liệu Vận hành |
| 2 | Bảng chuyến đi (`chuyen_di` → `stg_chuyen_di`) lọc `hoan_thanh` và gắn `ket_thuc_luc`, `gia_cuoc_vnd` | Có (đổi điều kiện lọc hoặc mốc kết thúc) | Trưởng khối Vận hành, Giám đốc Tài chính |
| 3 | Bảng thanh toán (`thanh_toan` → `stg_thanh_toan`) lọc `thanh_cong`, mang `so_tien` và `don_vi` | Có (đổi đơn vị tiền hoặc giao dịch hoàn tiền) | Giám đốc Tài chính, Trưởng khối Tài chính |
| 4 | Tổng hợp doanh thu theo kênh (`doanh_thu_theo_kenh`: `LEFT JOIN` và `COALESCE(SUM(so_tien), 0)`) | Có (cộng trực tiếp khác `don_vi`, thiếu quy đổi VND) | Giám đốc Tài chính, Trưởng nhóm Phân tích kinh doanh, Trưởng Marketing |
| 5 | Dashboard tuần và phân bổ ngân sách (`dashboard_doanh_thu` → `phan_bo_ngan_sach`) | Có (đổi cách cắt tuần hoặc công thức tỷ trọng) | Trưởng nhóm Phân tích kinh doanh, Trưởng Marketing, Giám đốc Tài chính |
