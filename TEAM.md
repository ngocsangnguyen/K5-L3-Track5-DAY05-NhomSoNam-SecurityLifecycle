# TEAM · Track 5 · Day 05

- **Tên nhóm**: Nhóm Số Năm
- **Lớp**: L3 - Track 5
- **Nhóm chấm chéo Checkpoint 1 của chúng tôi**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 5 và Checkpoint 1 vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | ngocsangnguyen |Nguyễn Ngọc Sang |2A202603444 | Phân loại 20 trường, ghép RACI và glossary/catalog vào Charter; phụ trách Lab 5 Chặng 1 · Nhận diện. |
| 2 | daothithuphuong-1801 |Đào Thị Thu Phương |2A202603457 | Phụ trách Lab 5 Chặng 2 · Che theo người nhận và kiểm tra bản xuất. |
| 3 | iat-123 |Trần Văn Tài |2A202603506 | Lập ma trận truy cập, xét 10 yêu cầu. Ghép phần chất lượng và lineage vào Charter. |
| 4 | doanlong9304 |Đoàn Gia Long |2A202603443 | Hoàn thiện lịch lưu giữ, kết luận Lab 5 và chốt Checkpoint 1. |


## Vai trong ba chu trình và Lab 5

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON), **Người đọc** (đọc to yêu cầu, giữ giờ, đối chiếu luật trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-05/lab-5.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · phân loại | ngocsangnguyen | daothithuphuong-1801 | iat-123 |
| Chu trình 2 · truy cập | daothithuphuong-1801 | iat-123 | doanlong9304 |
| Chu trình 3 · bảo vệ và vòng đời | iat-123 | doanlong9304 | ngocsangnguyen |
| Lab 5 | doanlong9304 | ngocsangnguyen | daothithuphuong-1801 |


## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @ngocsangnguyen

- Việc đã làm: Phụ trách phân loại 20 trường trong `ngay-05/phan-loai-truong.csv`, đối chiếu owner với RACI Ngày 2 và catalog Ngày 3, ghép hai mục này vào Charter. Xây dựng tám bộ nhận diện trong `ngay-05/nhan-dien.json`, kiểm trên tập dev và ghi kết quả trước/sau vào Chặng 1 của `ngay-05/lab-5.md`.
- Điều học được: Lớp bảo mật nội bộ và loại dữ liệu cá nhân theo pháp luật là hai quyết định cần ghi căn cứ riêng. Khi đo bộ nhận diện, F1 cao trên tập dev chỉ cho biết kết quả trên các mẫu đã gắn nhãn; vẫn phải xem báo nhầm, bỏ sót và rà bản đã che trước khi chia sẻ.


### @daothithuphuong-1801

- Việc đã làm: Phụ trách Lab 5 Chặng 2 · Che theo người nhận. Xác định người nhận là nhà khoa học dữ liệu, chọn `token` cho SDT (trường duy nhất cần nối chat với chuyến) và `thay:<NHÃN>` cho 7 loại còn lại trong `ngay-05/chinh-sach-che.json`. Chạy che trên tập kiểm (180 tin, 217 phát hiện), rà bản xuất và phát hiện họ tên ở mẫu "tôi là …" vẫn lọt, rồi bàn giao cho iat-123 kèm ghi chú lớp MAT.
- Điều học được: Trước đây tôi nghĩ che xong là dữ liệu an toàn. Giờ tôi biết token tất định vẫn nối được các bản ghi của cùng một người, nên dữ liệu đã token hóa vẫn là dữ liệu cá nhân (giả danh), và người giữ khóa phải tách khỏi người nhận dữ liệu. Tôi cũng bất ngờ khi F1 = 1.00 trên tập dev mà bản che tập kiểm vẫn lọt tên: điểm số chỉ phản ánh những mẫu có trong tập dev.

### @iat-123

- Việc đã làm: Phụ trách Lab 5 Chặng 3 · Truy cập. Điền đủ 16 ô (4 vai trò × 4 lớp) trong `ngay-05/ma-tran-truy-cap.csv`, chạy `scripts/kiem_truy_cap.py` trên 10 yêu cầu (6 CẤP, 1 CẤP MỘT PHẦN, 3 TỪ CHỐI) và ghi lý do từng quyết định cùng ví dụ tách nhiệm vụ vào Chặng 3 của `ngay-05/lab-5.md`. Đối chiếu ma trận với chính sách che ở Chặng 2 (SDT dùng `token`). Ghép mục Lineage và chất lượng dữ liệu từ Charter Ngày 4 vào Charter.
- Điều học được: Trước đây tôi nghĩ chỉ cần phân quyền theo vai trò (RBAC) là đủ. Qua bài lab, tôi nhận ra cần kết hợp thêm các thuộc tính như mục đích truy cập và ca làm việc (ABAC) để đảm bảo nguyên tắc đặc quyền tối thiểu. Ví dụ, Y03 và Y04 cùng sử dụng một ô trong ma trận nhưng cần hai mức quyền khác nhau. Nhóm chọn từ chối truy cập GPS của Y03 thay vì cấp dư quyền TOKEN và đề xuất sử dụng dữ liệu tổng hợp thay thế. Qua đó, tôi hiểu rằng phân quyền không chỉ dựa vào vai trò của người dùng mà còn phải dựa vào nhu cầu thực tế của từng công việc.

### @doanlong9304

- Việc đã làm: Tự đọc tài liệu, xác định thời hạn lưu giữ, xây dựng chính sách bảo vệ dữ liệu và đối chiếu owner giữa các ngày. Sử dụng AI để hỗ trợ gợi ý, tra cứu căn cứ pháp luật và rà soát nội dung.
- Điều học được: Hiểu cách phân loại dữ liệu theo mức độ bảo mật, áp dụng RBAC kết hợp ABAC, xác định trách nhiệm của owner và xây dựng lịch lưu giữ phù hợp với mục đích nghiệp vụ và quy định pháp luật. Đồng thời, nhận thức được sự cần thiết của việc kiểm chứng thông tin do AI cung cấp trước khi áp dụng.
