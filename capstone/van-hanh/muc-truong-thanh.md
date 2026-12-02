# Mức trưởng thành governance của CaseCo · Nhóm ABCXYZ

> Chép điểm nhóm đã chấm ở Ngày 2 rồi cập nhật dòng **Metadata và glossary** theo [handout 08](../../docs/handouts/08-exit-ticket-va-reflection.md). Điểm 1–5. Mọi điểm từ 2 trở lên phải có bằng chứng là **đường dẫn tới một file trong repo** ("cho tôi xem"). Ngày 3 kiểm bằng chứng của dòng Metadata và glossary trong repo này; các dòng khác ghi đường dẫn ở repo Ngày 2.

| Chiều | Điểm (1–5) | Bằng chứng (đường dẫn file) | Bước tiếp theo |
|---|---|---|---|
| Vai trò | 2 | `TEAM.md` và `capstone/catalog/README.md` đã phân tách Owner nghiệp vụ, Steward và Custodian (`IT`, `Data Engineering`), cần đối chiếu lại với bảng RACI Ngày 2. | Chép bảng RACI đầy đủ từ Ngày 2 vào `capstone/van-hanh/charter-v0.md` ở Ngày 12. |
| Cơ quan và quyết định | 2 | `capstone/thuat-ngu.md` và `capstone/catalog/hop-dong-chuyen-di.md` đã phân tầng người duyệt (`Trưởng khối`, `Chủ tịch hội đồng dữ liệu`); cần đối chiếu thêm điểm Ngày 2. | Ghi nhận quyết định thay đổi định nghĩa/hợp đồng chính thức vào `capstone/quyet-dinh/` khi vận hành. |
| Chính sách và tiêu chuẩn | 2 | `capstone/van-hanh/charter-v0.md` đã có quy tắc gắn nhãn AI, luồng duyệt thuật ngữ và nhịp rà soát định kỳ (tạm đánh giá theo repo Ngày 3, đối chiếu lại Ngày 2). | Bổ sung chính sách phạm vi chung và bảo mật dữ liệu ở các buổi sau. |
| Metadata và glossary | 4 | `capstone/catalog/README.md`, `capstone/thuat-ngu.md`, `capstone/catalog/lineage-doanh-thu-theo-kenh.md`, `capstone/catalog/lineage-tu-dong.md`, `capstone/catalog/golden-record-tai-xe.md`, `capstone/catalog/hop-dong-chuyen-di.md`, `capstone/van-hanh/charter-v0.md` | Theo dõi độ phủ sử dụng catalog thực tế và kiểm tra tự động ngưỡng hợp đồng theo chu kỳ để hướng tới mức 5. |
| Chất lượng dữ liệu | 2 | `capstone/catalog/hop-dong-chuyen-di.md` đã đặt ngưỡng bằng số (`0 mã trùng`, `100%`, chênh lệch `0 VND`) và `ngay-03/lab-catalog.md` đã xác định lỗi đơn vị `nghin_VND` bằng SQL. | Chuẩn hóa quy đổi `don_vi` trong `du-lieu/sql/03_doanh_thu_theo_kenh.sql` và tự động hóa kiểm tra lô hằng ngày ở Ngày 4. |
| Bảo vệ dữ liệu cá nhân | 2 | `capstone/catalog/README.md` đã phân loại cột `Dữ liệu cá nhân` (`Có`/`Không`) cho 11/11 bộ dữ liệu và `TEAM.md` đã ẩn Họ tên/MSSV trên fork công khai. | Hoàn thiện quy tắc che/mã hóa và kiểm soát truy cập `hanh_khach_id`, `tai_xe_id`, `sdt`, `tai_khoan_nhan_tien` ở Ngày 6. |

Chiều nhóm muốn nâng trước khi hết khóa, và vì sao: Nhóm ưu tiên nâng chiều **Chất lượng dữ liệu** (từ mức 2 lên mức 4) vì catalog và lineage đã chỉ ra điểm gãy trực tiếp ở khâu đơn vị `don_vi` và dữ liệu trùng tài xế (`-B`); nếu chưa chặn tự động ở pipeline và hợp đồng thì số doanh thu và phân bổ ngân sách vẫn có nguy cơ sai dù đã có định nghĩa.
