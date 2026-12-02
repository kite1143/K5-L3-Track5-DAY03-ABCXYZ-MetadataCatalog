# Phân công chi tiết theo từng thành viên · Nhóm ABCXYZ

> File theo dõi công việc nội bộ của nhóm (chỉ dùng tên GitHub). Mỗi người làm lần lượt từ Bước 1 đến hết phần của mình, chú ý các mốc **[ĐỒNG BỘ]** để khớp dữ liệu với nhau và tránh xung đột Git.

---

## 1. `PhiHoangNamRaymond` (Nghiệp vụ A · Thuật ngữ, Hợp đồng & Tổng hợp nộp bài)

### Trong giờ Lab 3 (12:00–12:45)
1. [ ] **Thiết lập repo & phân công (`12:00–12:03`):**
   - Kiểm tra fork nhóm đã thêm collaborator `kite1143` và `SonVinUni`.
   - Cập nhật `TEAM.md`: điền cột `Mảng trong lab` và `Phần việc phụ trách` cho cả 3 người; điền bảng `Vai trong ba ca` và mục `INDIVIDUAL` của mình (`### @PhiHoangNamRaymond`).
   - Mở `ngay-03/lab-catalog.md`: điền `**Nhóm:** ABCXYZ`, `**Ngày:** 02/12/2026`, và bảng `## Phân công` (dùng tên GitHub).
2. [ ] **Viết 2 thuật ngữ đầu tiên (`12:03–12:12`):** Mở `capstone/thuat-ngu.md` (hoặc nhập qua `docs/lab/lab-ngay-3.html` rồi xuất), thêm 2 dòng cho **`Chuyến hoàn thành`** và **`Doanh thu theo kênh`**. Mỗi dòng điền đủ cả 10 cột:
   - `Định nghĩa` (không để tiền tố `[AI, chưa duyệt]`)
   - `Sự kiện`
   - `Khoảng thời gian` (nêu rõ mốc tính & độ dài khoảng thời gian)
   - `Hệ thống nguồn`
   - `Không tính`
   - `Steward`, `Người duyệt` (1 chức danh đúng tầng, **không** ghi "hội đồng" hay "ban lãnh đạo")
   - `Phiên bản`, `Ngày hiệu lực`
3. [ ] **Soạn Hợp đồng dữ liệu `chuyen_di` (`12:12–12:27`):** Mở `capstone/catalog/hop-dong-chuyen-di.md`, điền lần lượt:
   - Thông tin đầu file: `**Bên tạo (owner):**` (chức danh nghiệp vụ, không phải IT/DE), `**Phiên bản:**`, `**Ngày hiệu lực:**`.
   - Bảng `## Schema và ý nghĩa`: điền ô `Ý nghĩa` đang trống (ví dụ `gia_cuoc_vnd`) và cột `Bắt buộc` nếu cần.
   - Bảng `## Chất lượng`: thêm ít nhất 1 quy tắc có `Ngưỡng` là **con số cụ thể** (kèm đơn vị/tỉ lệ đo được) và điền cột `Đo bằng`.
   - Mục `## Thay đổi`: `**Báo trước (ngày):**` (ghi số ngày, ví dụ `14 ngày`), `**Báo qua:**`, `**Ai duyệt thay đổi:**`.
   - Bảng `## Bên dùng`: điền đủ `Dùng vào việc gì` và `Người nhận thông báo` cho cả 4 hàng (`Khối Tài chính`, `Khối Vận hành`, `Marketing`, `Nhóm Phân tích kinh doanh`).
4. [ ] **[ĐỒNG BỘ với `kite1143` và `SonVinUni` · `12:27–12:35`]:**
   - Khớp danh sách người nhận thông báo trong hợp đồng và thuật ngữ với owner/kết quả tìm lỗi từ `SonVinUni`.
   - Thống nhất nội dung trình bày Demo 2 phút (kênh lỗi dữ liệu, bằng chứng SQL, owner cần báo).
5. [ ] **Gom bài, chạy tự kiểm cuối buổi & Push (`12:39–12:45`):**
   - Kiểm tra 3 file `ngay-03/ca-1-thuat-ngu.md`, `ca-2-lineage.md`, `ca-3-du-lieu-chu.md` đã có đủ.
   - Nhắc `kite1143` và `SonVinUni` hoàn tất phần của họ trên `main` (hoặc nhận file/đoạn sửa để gộp).
   - **Quan trọng:** Xóa cột `Họ và tên` và `MSSV` trong `TEAM.md` trước khi push lên fork công khai.
   - Chạy kiểm tra hình thức mốc cuối buổi (nếu lỗi `…` hoặc thiếu trường thì sửa ngay rồi chạy lại):
     ```powershell
     $env:PYTHONUTF8 = "1"
     py -m labkit
     ```
   - `git commit` và `git push origin main` trước `12:45`.

### Sau buổi học (Trước buổi Ngày 4)
6. [ ] **Mở rộng Glossary:** Bổ sung thêm ít nhất 8 thuật ngữ nữa vào `capstone/thuat-ngu.md` để đạt tối thiểu **10 thuật ngữ**.
7. [ ] **Cập nhật Charter:** Mở `capstone/van-hanh/charter-v0.md`, đổi tiêu đề `Nhóm …` thành `Nhóm ABCXYZ` và điền đủ **7 gạch đầu dòng** trong mục `## Glossary & catalog` (lấy số baseline độ phủ từ kết quả chạy `py -m labkit`), xóa hết ký tự `…` trong mục này.
8. [ ] **Phần cá nhân:** Viết bài cá nhân ($\le 500$ chữ + 1 hình lineage $\le 6$ bước) và nộp kèm link fork nhóm lên LMS.

---

## 2. `kite1143` (Nghiệp vụ B · Catalog, Lineage vẽ tay & Quan sát viên)

### Trong giờ Lab 3 (12:00–12:45)
1. [ ] **Mở form & chuẩn bị rubric (`12:00–12:03`):**
   - Mở `docs/lab/lab-ngay-3.html` bằng trình duyệt và đọc 5 tiêu chí chấm trong `RUBRIC.md`.
   - Điền mục `### @kite1143` ở phần `INDIVIDUAL` trong `TEAM.md` (hoặc gửi cho `PhiHoangNamRaymond` gộp).
2. [ ] **Điền Catalog 8 bộ dữ liệu đầu (`12:03–12:20`):** Mở `capstone/catalog/README.md`, điền đủ thông tin cho 8 dòng từ `su_kien_ung_dung` đến `phan_bo_ngan_sach` *(3 dòng `tai_xe_*` làm trước Ngày 4)*:
   - `Mô tả`: ngắn gọn, rõ nghĩa (không để `[AI, chưa duyệt]`).
   - `Owner`: ghi **chức danh nghiệp vụ** (không ghi Data Engineering, IT, hay tên phòng/khối/nhóm), không trùng `Custodian`.
   - `Steward`, `Custodian`: tách biệt rõ với `Owner`.
   - `Dữ liệu cá nhân`: bắt buộc ghi đúng `Có` hoặc `Không`.
   - `CDE`: ghi tên các cột trọng yếu (ví dụ `gia_cuoc_vnd`, `doanh_thu_vnd`...).
3. [ ] **Vẽ Lineage bằng tay (`12:20–12:30`):** Mở `capstone/catalog/lineage-doanh-thu-theo-kenh.md`:
   - Vẽ sơ đồ trong khối ```` ```mermaid ```` (`flowchart LR`, tối thiểu 3 cạnh dạng `a --> b`). **Lưu ý:** tên mọi nút trong sơ đồ phải khớp chính xác với tên `Bộ dữ liệu` trong `capstone/catalog/README.md`, kèm bước nằm ngoài SQL (như nguồn app/thanh toán gốc hoặc bước dùng báo cáo) nếu có.
   - Điền đầy đủ bảng các bước (`Bước | Bộ dữ liệu | Phép biến đổi | Có thể làm đổi con số? | Đổi thì ai phải được báo`), không để ô trống.
4. [ ] **[ĐỒNG BỘ với `SonVinUni` & `PhiHoangNamRaymond` · `12:30–12:35`]:**
   - So khớp bản vẽ tay với `capstone/catalog/lineage-tu-dong.md` do `SonVinUni` sinh ra.
   - Chốt danh sách bảng bị ảnh hưởng khi `thanh_toan` đổi và người cần báo.
5. [ ] **Chấm điểm với vai trò Quan sát viên (`12:39–12:43`):**
   - Rà soát 5 file bài làm của nhóm theo `RUBRIC.md`.
   - Điền mục `## Phiếu chấm của quan sát viên` trong `ngay-03/lab-catalog.md`: chấm `0`, `10` hoặc `20` cho từng tiêu chí trong 5 tiêu chí, điền `Ghi chú` và tính chính xác dòng `Tổng` (`X/100`), sau đó báo `PhiHoangNamRaymond` chạy `py -m labkit`.

### Sau buổi học (Trước buổi Ngày 4)
6. [ ] **Hoàn thiện nốt 3 dòng tài xế trong Catalog:** Điền đủ `Mô tả`, `Owner`, `Steward`, `Custodian`, `CDE` cho `tai_xe_ung_dung`, `tai_xe_ho_so`, `tai_xe_thanh_toan` trong `capstone/catalog/README.md` (đủ 11/11 dòng).
7. [ ] **Viết Golden record tài xế:** Mở `capstone/catalog/golden-record-tai-xe.md`, điền:
   - `**Owner của dữ liệu tài xế:**` (chức danh nghiệp vụ) và `**Steward:**`.
   - Bảng 4 trường (`Họ tên`, `Số điện thoại liên lạc`, `Biển số xe`, `Tài khoản nhận tiền`): chọn `Nguồn ưu tiên 1` và `Nguồn ưu tiên 2` **khác nhau** (từ 3 bảng `tai_xe_ung_dung`, `tai_xe_ho_so`, `tai_xe_thanh_toan`) và ghi quy tắc `Khi hai nguồn mâu thuẫn`.
   - Mục `## Bản ghi trùng`: viết quy tắc gộp các mã kết thúc bằng `-B`.
8. [ ] **Phần cá nhân:** Viết bài cá nhân ($\le 500$ chữ + 1 hình lineage $\le 6$ bước) và nộp kèm link fork nhóm lên LMS.

---

## 3. `SonVinUni` (Kỹ thuật · Pipeline, Lineage tự động & Tìm lỗi SQL)

### Trong giờ Lab 3 (12:00–12:45)
1. [ ] **Kiểm tra môi trường & sinh dữ liệu (`12:00–12:03`):**
   - Pull fork của nhóm về máy, mở PowerShell tại gốc repo và chạy:
     ```powershell
     $env:PYTHONUTF8 = "1"
     py check_setup.py
     ```
   - Chuẩn bị đoạn `### @SonVinUni` cho mục `INDIVIDUAL` trong `TEAM.md`.
2. [ ] **Chạy pipeline doanh thu (`12:03–12:12`):**
   - Chạy lệnh sau và ghi lại số liệu bất thường theo tuần/kênh:
     ```powershell
     py scripts/chay_pipeline.py
     ```
3. [ ] **Chạy phân tích tác động & sinh Lineage tự động (`12:12–12:20`):**
   - Kiểm tra các bảng phía sau bị ảnh hưởng nếu `thanh_toan` đổi và xuất file `capstone/catalog/lineage-tu-dong.md`:
     ```powershell
     py scripts/lineage.py --tac-dong thanh_toan
     py scripts/lineage.py --ghi
     ```
4. [ ] **Đọc SQL & truy tìm nguyên nhân giảm ~18% (`12:20–12:32`):**
   - Đọc các file trong `du-lieu/sql/` (`01_stg_chuyen_di.sql` đến `05_phan_bo_ngan_sach.sql`) và 3 file trong `du-lieu/sql/phan-tich/` (ba định nghĩa "chuyến hoàn thành").
   - Xác định rõ: kênh nào giảm ~18%, có mấy kênh như vậy, mức giảm nào là **lỗi dữ liệu** và mức nào là **dao động thật** (kèm bằng chứng cụ thể: tên bảng, file SQL, dòng/điều kiện lọc).
   - *(Nếu sửa SQL để thử nghiệm, nhớ chạy `git checkout du-lieu/sql/` để trả về bản gốc trước khi chốt bài.)*
5. [ ] **[ĐỒNG BỘ & Điền kết quả kỹ thuật (`12:32–12:39`)]:**
   - Điền câu trả lời (dạng gạch đầu dòng `- ...` dưới mỗi câu) cho 4 câu hỏi trong mục `## Câu hỏi kỹ thuật` của `ngay-03/lab-catalog.md`.
   - Điền mục `## Phân tích tác động` (thay thế `(chưa xác định)` và `(chưa chọn)`) và mục `## Kết quả của mảng kỹ thuật` (dạng gạch đầu dòng `- ...`) trong `capstone/catalog/lineage-doanh-thu-theo-kenh.md`.
   - Đẩy/gửi thay đổi để `kite1143` chấm điểm và `PhiHoangNamRaymond` chạy `py -m labkit` trước `12:45`.
6. [ ] **Hỗ trợ Demo (`12:45–13:00`):** Mở trực tiếp SQL/output hoặc file trên fork để trình bày bằng chứng lỗi dữ liệu ~18% trong phần demo 2 phút của nhóm.

### Sau buổi học (Trước buổi Ngày 4)
7. [ ] **Đối chiếu Lineage tự động vs vẽ tay:** Chạy lại `py scripts/lineage.py --ghi`, ghi ít nhất 1 điểm khác biệt (cùng lý do vì sao công cụ không thấy hoặc vì sao bản vẽ tay khác) vào mục `## So với lineage tự động` trong `capstone/catalog/lineage-doanh-thu-theo-kenh.md` (hoặc mục `So với lineage vẽ tay` trong `capstone/catalog/lineage-tu-dong.md`).
8. [ ] **Cập nhật Bảng mức trưởng thành:** Mở `capstone/van-hanh/muc-truong-thanh.md`, điền `Nhóm ABCXYZ`, điền đủ cả **6 dòng** (chép điểm các chiều còn lại từ Ngày 2, cập nhật dòng `Metadata và glossary` với điểm `1–5` và **đường dẫn tới file có thật trong repo**, ví dụ `capstone/catalog/README.md`), điền dòng cuối và xóa hết mọi ký tự `…`.
9. [ ] **Chạy kiểm tra mốc Ngày 4:** Sau khi cả 3 người xong phần sau buổi học, chạy kiểm tra lần cuối trước khi push `main`:
   ```powershell
   $env:PYTHONUTF8 = "1"
   py -m labkit --ngay-4
   ```
10. [ ] **Phần cá nhân:** Viết bài cá nhân ($\le 500$ chữ + 1 hình lineage $\le 6$ bước) và nộp kèm link fork nhóm lên LMS.
