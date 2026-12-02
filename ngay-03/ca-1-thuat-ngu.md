# Kiểm tra nhanh · Ca 1 · Public Health England (7/2020)

> Không chấm điểm. Nhóm điền trong 5 phút tổng kết sau Ca 1, đẩy lên fork cùng bài lab.
> Đọc trước `docs/ho-so-ca/phe-dinh-nghia-tu-vong.md`.

**Nhóm:** ABCXYZ
**Vai trong ca này:** trưởng nhóm: PhiHoangNamRaymond · thư ký: kite1143 · người trình bày: kite1143 · người phản biện: SonVinUni

## 1. Ba phương án, mỗi phương án một câu

| Phương án | Định nghĩa "ca tử vong do COVID" (sự kiện + cửa sổ thời gian + nguồn) |
| --- | --- |
| A · giữ nguyên | Mọi ca tử vong ở người từng có kết quả xét nghiệm COVID-19 dương tính, không giới hạn khoảng thời gian, tổng hợp từ hệ thống kết quả xét nghiệm và hồ sơ tử vong. |
| B · 28 ngày | Ca tử vong ở người có kết quả xét nghiệm COVID-19 dương tính xảy ra trong vòng 28 ngày kể từ ngày lấy mẫu dương tính đầu tiên, tổng hợp từ kết quả xét nghiệm và hồ sơ tử vong. |
| C · 60 ngày | Ca tử vong trong vòng 60 ngày sau xét nghiệm dương tính, hoặc sau 60 ngày nếu giấy chứng tử ghi COVID-19, tổng hợp từ kết quả xét nghiệm, hồ sơ tử vong và giấy chứng tử. |

## 2. Dữ liệu sai hay định nghĩa sai?

> Một hai câu: hệ thống của PHE có ghi sai ca tử vong nào không, hay vấn đề nằm ở chỗ khác?

- Hệ thống của PHE không ghi sai dòng dữ liệu tử vong hay xét nghiệm nào; vấn đề nằm ở **định nghĩa nghiệp vụ thiếu khoảng thời gian**, khiến cách đếm gộp cả các ca mất sau khi đã khỏi vì nguyên nhân khác.

## 3. Ai ký định nghĩa?

> Tên chức danh (không phải phòng ban) của người duyệt, và vì sao không phải đội dữ liệu.

- **Chức danh người duyệt:** Bộ trưởng Y tế (ở cấp quốc gia, tương ứng tầng cao nhất / Chủ tịch hội đồng dữ liệu ở CaseCo). Đội dữ liệu chỉ vận hành kỹ thuật cách tính, không chịu trách nhiệm giải trình về ý nghĩa con số công bố ra công chúng.

## 4. Áp vào CaseCo: "chuyến hoàn thành"

> Viết một định nghĩa đủ ba thành phần cho CaseCo. Ba con số ở Phụ lục 3 (5.083, 4.894, 5.247)
> khác nhau vì sao? Định nghĩa của nhóm cho ra con số nào?

- Định nghĩa: Số `chuyen_id` duy nhất có `trang_thai = 'hoan_thanh'` trong bảng `chuyen_di` của ứng dụng đặt xe, tính theo mốc `ket_thuc_luc` trong tuần báo cáo (00:00 thứ Hai đến trước 00:00 thứ Hai kế tiếp, giờ Việt Nam UTC+7), không tính chuyến hủy.
- Con số và lý do: Ba con số khác nhau vì đo ba sự kiện và cửa sổ khác nhau trên ba nguồn (`chuyen_di` đếm 5.083 chuyến kết thúc, `thanh_toan` đếm 4.894 giao dịch thanh toán không hoàn trong 7 ngày, `su_kien_ung_dung` đếm 5.247 lượt đặt không hủy trong 2 phút đầu). Định nghĩa của nhóm cho ra **5.083** chuyến (định nghĩa A, tách tên riêng cho hai chỉ số còn lại để không trùng tên).
