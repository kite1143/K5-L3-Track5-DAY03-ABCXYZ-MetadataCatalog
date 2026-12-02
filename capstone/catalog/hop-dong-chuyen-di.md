# Data contract · Bảng dữ liệu chuyến đi (`chuyen_di`)

> [AI, chưa duyệt] Đề xuất của phần nghiệp vụ A, Nhóm ABCXYZ. Các chức danh, ngưỡng và ngày dưới đây chờ nhóm cùng bên dùng duyệt; đây chưa phải SLA đang vận hành.

**Bên tạo (owner):** Trưởng khối Vận hành
**Steward:** Steward dữ liệu chuyến đi
**Custodian:** Data Engineering
**Phiên bản:** 0.1.0 (bản nháp)
**Ngày hiệu lực:** 2026-12-02 (dự kiến, chỉ áp dụng sau phê duyệt)

## Schema và ý nghĩa

| Trường | Kiểu | Bắt buộc | Ý nghĩa |
| --- | --- | --- | --- |
| chuyen_id | văn bản | Có | Mã chuyến không rỗng, duy nhất trên toàn bảng; mỗi chuyến một dòng. |
| hanh_khach_id | văn bản | Có | Mã hành khách; là định danh có thể liên kết cá nhân, không công khai giá trị. |
| tai_xe_id | văn bản | Có nếu hoàn thành | Mã tài xế thực hiện chuyến; được trống nếu hủy trước khi tài xế nhận. |
| kenh | văn bản | Có | Một trong ung_dung, doi_tac, doanh_nghiep; nguồn kênh đặt của chuyến. |
| doi_tac_id | văn bản | Có khi kenh = doi_tac | Mã đối tác tiếp nhận lượt đặt; được trống với kênh khác. |
| trang_thai | văn bản | Có | hoan_thanh hoặc huy; hoan_thanh là tài xế đã kết thúc chuyến, không khẳng định đã thu tiền. |
| dat_luc | thời điểm | Có | Lúc khách đặt, định dạng YYYY-MM-DD HH:MM:SS, giờ Việt Nam UTC+7. |
| ket_thuc_luc | thời điểm | Có nếu hoàn thành | Lúc tài xế kết thúc chuyến, cùng định dạng và múi giờ với dat_luc; là mốc phân kỳ vận hành. |
| gia_cuoc_vnd | số nguyên | Có nếu hoàn thành | Giá cước toàn chuyến mà ứng dụng ghi khi kết thúc, đơn vị 1 VND, không phải nghìn VND, không phải số tiền đã thu; không tự cộng thêm hoặc trừ thuế, phí, chiết khấu. Cơ cấu thuế/phí/khuyến mại chưa có trong mẫu và phải được owner xác nhận trong phiên bản tiếp theo trước khi dùng để ghi nhận doanh thu kế toán. |

## Chất lượng

Kiểm từng lần nạp hằng ngày, trên toàn bộ lô và toàn bảng sau nạp. Tỷ lệ lỗi = số dòng vi phạm / số dòng thuộc tập áp dụng × 100. Tập rỗng ghi N/A và kiểm độ đầy đủ lô riêng, không coi là tự động đạt 100%.

| Quy tắc | Ngưỡng | Đo bằng |
| --- | --- | --- |
| Mã chuyến duy nhất và không rỗng | 0 mã trùng; 0 dòng có mã NULL hoặc chỉ có khoảng trắng | Đếm nhóm chuyen_id có COUNT(*) > 1 trên toàn bảng; đếm NULL và TRIM(chuyen_id) rỗng trong lô. |
| Trường bắt buộc chung đầy đủ | 0% dòng thiếu hanh_khach_id, kenh, trang_thai hoặc dat_luc | Kiểm NULL và chuỗi rỗng sau TRIM từng trường trong toàn bộ lô. |
| Kênh và trạng thái đúng miền | 100% dòng có kenh và trang_thai thuộc tập giá trị trong schema | Đếm giá trị ngoài miền, bao gồm cả NULL, trong mỗi lô. |
| Chuyến hoàn thành có tài xế, thời điểm kết thúc và giá cước | 100% dòng hoan_thanh đủ 3 trường | Lọc trang_thai = hoan_thanh; kiểm tai_xe_id không rỗng, ket_thuc_luc parse được, gia_cuoc_vnd không NULL. |
| Thời điểm hợp lệ và đúng thứ tự | 0 dòng dat_luc sai định dạng; 0 chuyến hoàn thành có ket_thuc_luc < dat_luc | Parse đúng định dạng schema, kiểm round-trip và so thời điểm cùng múi giờ; NULL được tính là vi phạm ở trường bắt buộc. |
| Giá cước đúng kiểu và đơn vị | 100% giá cước không rỗng là số nguyên không âm, đơn vị VND | Kiểm kiểu trước ép kiểu; đối chiếu schema nguồn khai báo VND và tổng giá cước lô nguồn với lô nạp, chênh lệch 0 VND. Không thể phát hiện mọi lỗi đơn vị chỉ bằng tên cột. |
| Chuyến đối tác xác định được đối tác | 100% dòng kenh = doi_tac có doi_tac_id không rỗng | Lọc kenh = doi_tac rồi đếm NULL hoặc chuỗi rỗng sau TRIM. |

Ngưỡng 100% dành cho định danh, phân kỳ và đơn vị vì lỗi ở đây có thể làm sai JOIN và báo cáo. Đây là mục tiêu đề xuất, chưa phải kết quả đã đo trên dữ liệu. Khi không đạt, custodian cách ly lô, giữ báo cáo ở bản đã kiểm gần nhất, báo owner và bốn đầu mối dưới đây trong 1 giờ kể từ phát hiện; steward ghi nhận nguyên nhân và phương án xử lý. Chỉ công bố lại sau khi đối soát đạt.

## Thay đổi

**Báo trước (ngày):** 14 ngày
**Báo qua:** Issue trên fork chung, nhãn data-contract-change; gắn @PhiHoangNamRaymond, @kite1143 và @SonVinUni để nhóm chuyển thông tin cho bốn chức danh bên dùng. Đây là quy trình đề xuất, chưa xác nhận nhãn hay thông báo đã được tạo.
**Ai duyệt thay đổi:** Chủ tịch hội đồng dữ liệu

Owner trình đề xuất có schema cũ/mới, lý do, phân tích tác động và kế hoạch chuyển đổi. Người duyệt chỉ ký sau khi bốn đầu mối xác nhận đã nhận thông tin; Data Engineering triển khai và steward kiểm lại. Thay đổi phá vỡ tương thích phải tăng phiên bản chính, lưu bản định nghĩa cũ và thông báo ảnh hưởng tới số đã công bố. Lỗi khẩn được cách ly ngay, không dùng quy tắc 14 ngày để trì hoãn ngăn số sai.

## Bên dùng

| Bên dùng | Dùng vào việc gì | Người nhận thông báo |
| --- | --- | --- |
| Khối Tài chính | Đối soát chuyến và thanh toán, kiểm đơn vị và kỳ báo cáo trước khi dùng số liệu tài chính. | Trưởng khối Tài chính |
| Khối Vận hành | Theo dõi số chuyến hoàn thành, chuyến hủy và hiệu quả vận hành theo thời điểm kết thúc. | Trưởng khối Vận hành |
| Marketing | Kết hợp doanh thu đã đối soát để đề xuất ngân sách theo kênh; không coi lượt đặt là chuyến hoàn thành. | Trưởng Marketing |
| Nhóm Phân tích kinh doanh | Xây dashboard, kiểm các phép biến đổi và ghi phiên bản chỉ số khi công bố. | Trưởng nhóm Phân tích kinh doanh |

## Ranh giới và điểm cần đồng bộ

- Hợp đồng này áp dụng cho chuyen_di; không chứng nhận chất lượng thanh_toan. Bên sở hữu thanh toán cần hợp đồng riêng về so_tien, don_vi, hoàn tiền và khóa liên kết.
- Nhóm kỹ thuật cung cấp bằng chứng đối soát; catalog cần thống nhất owner của chuyen_di với chức danh đề xuất ở đây. Các phê duyệt chưa có phải được ghi nhận trước khi công bố bản chính thức.
