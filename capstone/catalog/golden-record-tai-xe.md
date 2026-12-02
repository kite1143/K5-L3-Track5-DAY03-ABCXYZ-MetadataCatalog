# Golden record · Tài xế

> Ví dụ hư cấu ở CaseCo. Ba hệ thống cùng giữ thông tin tài xế: `tai_xe_ung_dung`, `tai_xe_ho_so`, `tai_xe_thanh_toan`. File này ghi quy tắc chọn nguồn (survivorship) cho từng trường.

**Owner của dữ liệu tài xế:** Trưởng khối Vận hành
**Steward:** Steward dữ liệu Vận hành

| Trường | Nguồn ưu tiên 1 | Nguồn ưu tiên 2 | Khi hai nguồn mâu thuẫn |
| --- | --- | --- | --- |
| Họ tên | `tai_xe_ho_so` | `tai_xe_ung_dung` | Lấy theo `tai_xe_ho_so` (đã đối chiếu giấy tờ tùy thân có dấu tiếng Việt đầy đủ); nếu sai khác chính tả, Steward dữ liệu Vận hành kiểm tra lại bản chụp CCCD rồi cập nhật nguồn gốc. |
| Số điện thoại liên lạc | `tai_xe_thanh_toan` | `tai_xe_ho_so` | Nếu `tai_xe_thanh_toan` khác `tai_xe_ho_so` (như trường hợp `TX0023`), ưu tiên bản có xác thực OTP gần nhất hoặc gọi xác minh hai chiều với tài xế trước khi đồng bộ sang hai hệ thống còn lại. |
| Biển số xe | `tai_xe_ho_so` | `tai_xe_ung_dung` | Lấy theo `tai_xe_ho_so` (đã đối chiếu giấy đăng ký xe, không dùng biển số tự nhập trên ứng dụng khi chưa duyệt giấy tờ); tài xế đổi xe phải nộp hồ sơ xác minh trong 24 giờ. |
| Tài khoản nhận tiền | `tai_xe_thanh_toan` | `tai_xe_ho_so` | Tuyệt đối không gộp hay ghi đè tự động: tạm giữ lệnh chi trả khi có thay đổi bất thường hoặc lệch tên chủ tài khoản, yêu cầu tài xế xác thực và Steward dữ liệu Tài chính duyệt thủ công trước khi mở chi trả. |

## Bản ghi trùng

Ứng dụng tài xế có các mã kết thúc bằng `-B`: cùng một người đăng ký hai lần. Quy tắc gộp của nhóm:

- **Xác định bản ghi trùng:** đối chiếu đồng thời số điện thoại (`sdt`), biển số xe (`bien_so`) và họ tên chuẩn hóa không dấu trên `tai_xe_ung_dung` (áp dụng cho các cặp `-B` như `TX0007`/`TX0007-B`, `TX0031`/`TX0031-B`, `TX0058`/`TX0058-B`, `TX0084`/`TX0084-B`, `TX0102`/`TX0102-B`).
- **Giữ mã gốc:** giữ mã chính không có đuôi `-B` (đã liên kết với `tai_xe_ho_so` và `tai_xe_thanh_toan`), đánh dấu mã `-B` là trùng lặp (`merged_into = mã gốc`) và khóa đăng ký mới trên ứng dụng.
- **Xử lý chuyến cũ và thanh toán:** ánh xạ toàn bộ lịch sử chuyến (`chuyen_di.tai_xe_id`) và giao dịch gắn với mã `-B` về mã gốc qua bảng `driver_id_map` để không mất dữ liệu lịch sử và không đếm trùng số tài xế.
- **Phê duyệt gộp:** Steward dữ liệu Vận hành lập danh sách đối soát, **Trưởng khối Vận hành** duyệt trước khi Data Engineering thực hiện gộp.
