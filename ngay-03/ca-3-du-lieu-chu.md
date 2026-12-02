# Kiểm tra nhanh · Ca 3 · Target Canada (mùa thu 2012)

> Không chấm điểm. Nhóm điền trong 5 phút tổng kết sau Ca 3, đẩy lên fork cùng bài lab.
> Đọc trước `docs/ho-so-ca/target-canada-du-lieu-chu.md`.

**Nhóm:** ABCXYZ
**Vai trong ca này:** trưởng nhóm: SonVinUni · thư ký: PhiHoangNamRaymond · người trình bày: PhiHoangNamRaymond · người phản biện: kite1143

## 1. Lỗi nên bị chặn ở đâu?

| Lỗi | Lẽ ra phải chặn ở bước nào, bằng quy tắc gì |
| --- | --- |
| Inch thay vì cm | Chặn ở bước nhà cung cấp gửi / lúc nhập SAP bằng trường đơn vị bắt buộc (`cm`) và kiểm tra ngưỡng kích thước hợp lệ. |
| Sai thứ tự dài · rộng · cao | Chặn lúc nhập bằng schema định nghĩa rõ từng chiều và ràng buộc kiểm tra thứ tự/tỷ lệ hợp lý với loại sản phẩm. |
| Sai đơn vị tiền | Chặn ở cổng nhập liệu và data contract: bắt buộc khai báo mã tiền tệ (`CAD`), từ chối nếu khác chuẩn hoặc không có tỷ giá quy đổi. |
| Dữ liệu giả để "cho qua" | Chặn trước khi nạp bằng quy tắc kiểm tra danh sách giá trị giả mặc định (ví dụ `999`, `TBD`, `test`), thiếu trường bắt buộc thì từ chối lô. |

## 2. Nguồn sự thật

> "Nguồn sự thật" cho một sản phẩm (hoặc một tài xế ở CaseCo) nghĩa là gì? Một hai câu.

- Là bản ghi duy nhất đã được đối soát và tin cậy nhất (golden record), làm chuẩn chung cho mọi hệ thống và phòng ban thay vì mỗi nơi giữ một bản lệch nhau. Mỗi trường trong nguồn sự thật phải có quy tắc chọn nguồn ưu tiên (survivorship) rõ ràng.

## 3. Áp vào CaseCo: tài xế Nguyễn Văn An

> Tài xế xuất hiện ở ba hệ thống. Với mỗi trường, hệ thống nào thắng và vì sao?

| Trường | Hệ thống ưu tiên 1 | Lý do |
| --- | --- | --- |
| Họ tên | Nhóm Quản lý tài xế (`tai_xe_ho_so`) | Đối chiếu từ giấy tờ tùy thân có dấu tiếng Việt đầy đủ (`Nguyễn Văn An`), không bị mất dấu hay viết hoa toàn bộ. |
| Biển số | Nhóm Quản lý tài xế (`tai_xe_ho_so`) | Xác minh theo giấy đăng ký xe và được cập nhật mới nhất (9/2026), trong khi hệ thống thanh toán không lưu. |
| Số điện thoại | Hệ thống thanh toán (`tai_xe_thanh_toan`) | Cập nhật gần nhất (11/2026) và gắn với xác thực nhận tiền thực tế của tài xế. |
| Tài khoản nhận tiền | Hệ thống thanh toán (`tai_xe_thanh_toan`) | Là hệ thống gốc duy nhất quản lý và đối soát tài khoản chi trả cho tài xế. |

## 4. Năm cam kết cho hợp đồng dữ liệu

> Mỗi cam kết phải kiểm tra được: có đơn vị, có ngưỡng bằng số, có số ngày báo trước.

1. `gia_cuoc_vnd` luôn dùng đơn vị `1 VND`, số nguyên không âm, sai khác tổng lô so với nguồn `0 VND` (đo 100% mỗi lần nạp).
2. `chuyen_id` duy nhất và không rỗng: `0` mã trùng và `0` dòng `NULL` hoặc chuỗi rỗng trên toàn bảng.
3. 100% dòng có `trang_thai = 'hoan_thanh'` phải đủ `tai_xe_id`, `ket_thuc_luc` (đúng định dạng `YYYY-MM-DD HH:MM:SS` UTC+7) và `gia_cuoc_vnd`.
4. 100% dòng có `kenh` và `trang_thai` thuộc đúng tập giá trị cho phép (`ung_dung`/`doi_tac`/`doanh_nghiep`; `hoan_thanh`/`huy`).
5. Mọi thay đổi phá vỡ schema, đơn vị hoặc quy tắc lọc phải báo trước ít nhất `14 ngày` qua kênh đã thống nhất cho đủ 4 đầu mối bên dùng và được `Chủ tịch hội đồng dữ liệu` duyệt.
