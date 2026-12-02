# TEAM · Track 5 · Day 03

- **Tên nhóm:** ABCXYZ
- **Lớp:** L3 Track 5

## Thành viên và mảng trong Lab 3

Phân công theo TODO-LAB3.md; chỉ dùng tên GitHub trong bản công khai.

| STT | Tên GitHub | Mảng trong lab | Phần việc phụ trách |
| ---: | --- | --- | --- |
| 1 | PhiHoangNamRaymond | Nghiệp vụ A, tổng hợp | Glossary, hợp đồng chuyen_di, mục Glossary & catalog trong charter, tổng hợp tự kiểm và chuẩn bị nộp. |
| 2 | kite1143 | Nghiệp vụ B, quan sát viên | Catalog, lineage vẽ tay, golden record tài xế, chấm phiếu quan sát. |
| 3 | SonVinUni | Kỹ thuật | Pipeline, lineage tự động, phân tích SQL, đối chiếu lineage và bảng mức trưởng thành. |

## Vai trong ba ca

Chưa có dữ liệu về vai đã đảm nhiệm thực tế. Bảng dưới là phương án luân phiên đề xuất, không phải xác nhận hoạt động đã diễn ra. Nhóm có 3 người nên người ghi kiêm trình bày.

| Ca | Dẫn | Ghi | Trình bày | Phản biện |
| --- | --- | --- | --- | --- |
| Ca 1 · PHE | PhiHoangNamRaymond | kite1143 | kite1143 | SonVinUni |
| Ca 2 · Citigroup | kite1143 | SonVinUni | SonVinUni | PhiHoangNamRaymond |
| Ca 3 · Target Canada | SonVinUni | PhiHoangNamRaymond | PhiHoangNamRaymond | kite1143 |

## INDIVIDUAL

### @PhiHoangNamRaymond

- **Phần tôi đã đóng góp:** Đã chuẩn bị với hỗ trợ AI bản nháp 10 thuật ngữ, hợp đồng chuyen_di, mục Glossary & catalog của charter, thông tin phân công và kết quả tự kiểm. Nội dung nghiệp vụ đang chờ nhóm duyệt; chưa xác nhận nộp LMS hoặc push GitHub.
- **Điều tôi học được:** [Nháp để cá nhân xác nhận] Một tên chỉ số cần sự kiện, khoảng thời gian và nguồn cụ thể. Hợp đồng phải ghi rõ đơn vị, ngưỡng đo và đầu mối nhận thay đổi; bảng qua kiểm hình thức vẫn cần người chịu trách nhiệm duyệt nội dung.

### @kite1143

- **Phần tôi đã đóng góp:** Điền catalog 8 bộ dữ liệu đầu trên đường đi của doanh thu (`su_kien_ung_dung` đến `phan_bo_ngan_sach`), vẽ tay sơ đồ lineage (`capstone/catalog/lineage-doanh-thu-theo-kenh.md`) và rà soát chấm điểm theo rubric với vai trò quan sát viên.
- **Điều tôi học được:** Phân biệt rõ Owner (chức danh nghiệp vụ chịu trách nhiệm về ý nghĩa dữ liệu), Steward và Custodian (Data Engineering/IT), cũng như cách đối chiếu lineage vẽ tay với lineage sinh tự động từ SQL để phát hiện bước nằm ngoài truy vấn và điểm làm đổi số liệu.

### @SonVinUni

- **Phần tôi đã đóng góp:** Tôi chạy pipeline doanh thu, tạo lineage từ SQL và kiểm tra những bảng nào bị ảnh hưởng khi `thanh_toan` thay đổi.
- **Điều tôi học được:** Khi thấy doanh thu giảm, tôi xem thêm số chuyến và doanh thu bình quân mỗi chuyến. Nếu hai số liệu biến động khác nhau, tôi kiểm tra lại cách tính trong SQL trước khi kết luận.
