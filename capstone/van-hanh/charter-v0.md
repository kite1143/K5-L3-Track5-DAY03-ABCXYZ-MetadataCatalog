# Charter quản trị dữ liệu CaseCo · v0 · Nhóm ABCXYZ

> Đã rà soát mục Glossary & catalog ngày 2026-12-02 (Nhóm ABCXYZ); giữ làm charter v0 chờ đối chiếu RACI Ngày 2 ở Ngày 12.

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Chép bảng RACI nhóm làm ở Ngày 2 vào đây ở Ngày 12.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): Chủ tịch hội đồng dữ liệu; steward giữ nội dung hằng ngày, Data Engineering vận hành công cụ. Đây là phân vai đề xuất, cần khớp RACI Ngày 2 trước duyệt.
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): ngày 2026-12-02, baseline đầu buổi là owner 0/11, mô tả đã duyệt 0/11, dữ liệu cá nhân 3/11, đủ cả ba 0/11 (0%); sau khi hoàn tất phần nhóm Ngày 3 đạt owner 11/11, mô tả đã duyệt 11/11, dữ liệu cá nhân 11/11, đủ cả ba 11/11 (100%). Đo bằng `labkit` tại repo nhóm.
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): đến 2027-03-02, đủ cả ba 11/11 bộ dữ liệu trong phạm vi lab; 100% mô tả trong 11 dòng được steward đối chiếu schema và owner xác nhận, ghi ngày và bằng chứng duyệt. Kiểm lại toàn bộ 11 dòng mỗi tháng, mục tiêu 0 mô tả sai đơn vị, sai kỳ hoặc sai nguồn.
- Quy tắc mô tả do AI viết: luôn gắn [AI, chưa duyệt]; không tính vào độ phủ đã duyệt. Steward đối chiếu schema, SQL và ngoại lệ, owner chấp thuận trước khi bỏ nhãn; lưu dấu duyệt trong commit hoặc issue. Không đưa giá trị dữ liệu cá nhân vào prompt; AI chỉ đề xuất vai trò, người có trách nhiệm quyết định.
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): steward soạn bản nháp; owner và bên dùng phản biện; thuật ngữ dùng một khối do trưởng khối ký, dùng nhiều khối do Chủ tịch hội đồng dữ liệu ký. Trạng thái: nháp → chờ duyệt → đã duyệt → ngừng dùng. Lưu sự kiện, cửa sổ thời gian, nguồn, ngoại lệ, phiên bản, ngày hiệu lực và người ký; thay đổi làm đổi số phải báo bên dùng trước 14 ngày, giữ lịch sử phiên bản.
- Nhịp rà lại catalog và glossary: rà hằng tuần trong lab, sau đó mỗi tháng; rà ngay khi schema, đơn vị, logic SQL hoặc owner đổi. Steward mở đợt rà; owner xác nhận kết quả và Data Engineering cập nhật công cụ. Trước mỗi lần nộp chạy labkit đúng mốc.
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: điền chữ cho đủ ô, tự bỏ nhãn AI hoặc bỏ dòng khó khỏi mẫu để tăng tỷ lệ. Giữ mẫu số 11, kiểm bằng chứng duyệt và đối chiếu toàn bộ dòng với nguồn; báo riêng độ phủ, số nháp AI và số sai ngữ nghĩa. Labkit kiểm hình thức; owner chịu trách nhiệm chất lượng nội dung.

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4.

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

## Vòng đời và lưu giữ

Điền ở Ngày 8.
