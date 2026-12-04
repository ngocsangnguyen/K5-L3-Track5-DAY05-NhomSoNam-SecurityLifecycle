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

## Thứ tự bàn giao

Các lượt theo thứ tự tên GitHub trong bảng thành viên. Mỗi người bắt đầu chặng Lab 5 khi người trước đã bàn giao. Các lệnh chạy từ thư mục gốc bằng PowerShell.

| Lượt | Việc cần làm | Xong lượt khi |
|---|---|---|
| **1 · ngocsangnguyen · Chuẩn bị và Chặng 1 Nhận diện** | Đối chiếu 20 trường trong `ngay-05/phan-loai-truong.csv` với RACI và catalog Ngày 2–3, ghép hai mục tương ứng vào `capstone/van-hanh/charter-v0.md`. Chạy `python scripts/quet_pii.py` lấy mốc ban đầu. Hoàn thiện EMAIL, SDT, CCCD, BIEN_SO, STK, THE trong `ngay-05/nhan-dien.json`; chỉ chỉnh theo tập dev. Ghi precision, recall, F1 trước/sau, báo nhầm, bỏ sót và nguồn mẫu vào Chặng 1 của `ngay-05/lab-5.md`. | Bảng phân loại đủ 20 trường và bộ nhận diện chạy được trên dev. Giao **daothithuphuong-1801** `nhan-dien.json`, kết quả Chặng 1, bảng phân loại và các điểm còn cần kiểm chứng. |
| **2 · daothithuphuong-1801 · Chặng 2 Che** | Xác định người nhận bản đã che theo tình huống trong handout, chọn toán tử cho từng loại trong `ngay-05/chinh-sach-che.json` và giải thích tại Chặng 2 của `ngay-05/lab-5.md`. Chạy `python scripts/quet_pii.py --tap kiem --che` sau khi nhận bộ nhận diện đã chốt. | Kiểm tra 10 dòng của `ket-qua/chat_kiem_da_che.csv`. Giao **iat-123** chính sách che, bản đã che và ghi chú về người nhận cùng dữ liệu còn có thể nhận diện. Giữ tệp phát hiện chứa giá trị gốc và khóa token ngoài phần bàn giao. |
| **3 · iat-123 · Truy cập** | Dùng lớp của từng trường và thông tin người nhận từ lượt 2 để điền đủ 4 vai trò × 4 lớp trong `ngay-05/ma-tran-truy-cap.csv`. Chạy `python scripts/kiem_truy_cap.py`, ghi kết quả Y01–Y10, nhận xét và một ví dụ tách nhiệm vụ vào Chặng 3 của `ngay-05/lab-5.md`. Đối chiếu ma trận với chính sách che. Ghép mục lineage và chất lượng từ fork Ngày 4 vào Charter. | Giao **doanlong9304** ma trận đã kiểm và các điểm cần đối chiếu giữa quyền truy cập với bản đã che. Chặng 3 có đủ 10 quyết định, kể cả lý do và kết quả chạy lại nếu nhóm sửa ma trận. |
| **4 · doanlong9304 · Lưu giữ và Checkpoint 1** | Dựa vào `du-lieu/kho_luu_tru.csv` và `du-lieu/giu_phap_ly.csv` để hoàn thiện lịch cho 10 tập trong `ngay-05/lich-luu-giu.csv`. Chạy `python scripts/kiem_luu_giu.py`, ghi tổng số dòng theo việc, trả lời bốn câu Chặng 4 và viết kết luận. Dùng đầu ra ba lượt trước để viết chín ý Ngày 5 trong Charter, liên kết bảng phân loại, ma trận và lịch lưu giữ. | Điền sáu dòng bằng chứng trong `capstone/checkpoint-1.md`, soát owner của ba CDE, ghi điểm yếu nhất và cách sửa. Chạy lần lượt `python -m labkit` và `python -m labkit --checkpoint-1`. **Bàn giao cho cả nhóm** khi cả hai báo sẵn sàng và nội dung đã đối chiếu với `RUBRIC.md`. |

iat-123 lưu ý rằng script thực tế có xét `muc_dich_duoc_phep` khi ô này có giá trị. Dùng đúng tên mục đích trong tệp yêu cầu để kết quả chạy phản ánh quyết định của nhóm.

Trong giờ, cả nhóm đổi vai theo bảng bên dưới và làm sáu tình huống bảo vệ ở Chu trình 3. Cuối buổi, người 4 điều phối phần chấm chéo theo Handout 14. Mỗi thành viên tự ghi mục INDIVIDUAL, làm phiếu ra lớp và viết bài tối đa 400 chữ trước Ngày 6 theo Handout 15.

## Vai trong ba chu trình và Lab 5

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON), **Người đọc** (đọc to yêu cầu, giữ giờ, đối chiếu luật trên slide), **Người chạy** (chạy script, ghi kết quả vào `ngay-05/lab-5.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · phân loại | ngocsangnguyen | daothithuphuong-1801 | iat-123 |
| Chu trình 2 · truy cập | daothithuphuong-1801 | iat-123 | doanlong9304 |
| Chu trình 3 · bảo vệ và vòng đời | iat-123 | doanlong9304 | ngocsangnguyen |
| Lab 5 | doanlong9304 | ngocsangnguyen | daothithuphuong-1801 |

Người không có tên trong một hàng phụ trách soát chéo kết quả của phần đó. Qua bốn hàng, mỗi thành viên giữ mỗi vai một lần. Người phụ trách từng chặng Lab 5 theo bảng bàn giao ở trên điều phối và chịu trách nhiệm về đầu ra của chặng, dù vai gõ, đọc hoặc chạy trong giờ được luân phiên.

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
