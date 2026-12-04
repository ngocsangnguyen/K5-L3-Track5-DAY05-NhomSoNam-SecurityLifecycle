# Lab 5 · Ai được xem, ở dạng nào, trong bao lâu · NhomSoNam

> Điền trong giờ. Mỗi ô "…" phải được thay bằng nội dung thật trước khi chạy `python3 -m labkit`.
> Ghi đúng kết quả máy in ra; không chạy lại cho tới khi đẹp.

## Chặng 1 · Nhận diện dữ liệu cá nhân trong chat (tập dev)

| Lần chạy | Bộ nhận diện đã có | Precision | Recall | F1 | Báo nhầm đáng chú ý nhất |
|---|---|---:|---:|---:|---|
| Khởi đầu | EMAIL, SDT đơn giản | 1.00 | 0.14 | 0.25 | Không có trên dev; bỏ sót nhiều số điện thoại có dấu cách hoặc dấu chấm |
| Sau khi sửa | EMAIL, SDT, CCCD, BIEN_SO, STK, THE, HO_TEN, DIA_CHI | 1.00 | 1.00 | 1.00 | Không có trên dev; cả 84 nhãn được nhận diện |

- Bộ nhận diện nào khó nhất, vì sao: STK vì một dãy 9–14 chữ số còn có thể là mã khiếu nại hoặc mã giao dịch. Bộ này dùng điểm khởi đầu thấp hơn ngưỡng 0.5, chỉ vượt ngưỡng khi có ngữ cảnh tài khoản trong 40 ký tự trước.
- Một báo nhầm nhóm cố ý chấp nhận (và vì sao chấp nhận được): Không có báo nhầm trên tập dev ở lần chạy sau khi sửa, nên chưa có trường hợp thực tế để nhóm chấp nhận. Nhóm cần ghi lại nếu thấy báo nhầm khi rà bản xuất ở Chặng 2.
- Nguồn của các mẫu regex (`Nhóm` hoặc tên công cụ AI và phần nhóm sửa): EMAIL giữ từ mẫu repo. Codex viết các mẫu SDT, CCCD, BIEN_SO, STK, THE, HO_TEN, DIA_CHI dựa trên cú pháp trong `docs/handouts/13-huong-dan-lab-5.md`, rồi kiểm bằng `scripts/quet_pii.py` trên tập dev. CCCD dùng `ma_tinh_cccd`, THE dùng `luhn`. HO_TEN cần từ ngữ cảnh trước tên; DIA_CHI tìm cụm bắt đầu bằng số nhà. Không dùng tập kiểm để chỉnh mẫu. F1 tổng 1.00 chỉ phản ánh 60 tin nhắn dev đã gắn nhãn.

## Chặng 2 · Che theo người nhận

| Loại | Toán tử trong `chinh-sach-che.json` | Người nhận bản đã che | Vì sao chọn toán tử này |
|---|---|---|---|
| SDT | `token` | Nhà khoa học dữ liệu (nhóm phân tích) | SDT là khóa nhận diện khách duy nhất trong chat. Token HMAC tất định cho phép nối chat với chuyến và đếm theo khách mà không lộ số. Chỉ SDT dùng token vì chỉ loại này cần nối bảng. |
| CCCD | `thay:<CCCD>` | Nhà khoa học dữ liệu | Phân tích không cần biết số căn cước hay nối theo nó. Chỉ cần biết tin nhắn có nhắc tới CCCD. Token sẽ tạo thêm một khóa liên kết không cần thiết. |
| STK | `thay:<STK>` | Nhà khoa học dữ liệu | Số tài khoản là dữ liệu tài chính. Nhóm phân tích không có mục đích nào cần giá trị hay khóa nối của nó, nên thay bằng nhãn. |
| THE | `thay:<THE>` | Nhà khoa học dữ liệu | Số thẻ thanh toán không được rời hệ thống thanh toán. `che:4` chỉ hợp với tổng đài viên cần đối chiếu 4 số cuối với khách, không hợp với người phân tích. |
| HO_TEN | `thay:<HO_TEN>` | Nhà khoa học dữ liệu | Việc nối theo khách đã dùng token SDT, nên không cần token tên. Tên dễ trùng và đổi cách viết, nên token tên vừa thừa vừa nối sai. |

EMAIL, BIEN_SO và DIA_CHI cũng dùng `thay:<NHÃN>`, cùng lý do: người phân tích không cần giá trị và cũng không cần nối theo các trường này.

Kết quả chạy `python scripts/quet_pii.py --tap kiem --che` (khóa đặt qua biến môi trường, không ghi vào repo): 180 tin, 217 phát hiện, ngưỡng 0.5. Rà 10 dòng đầu của `ket-qua/chat_kiem_da_che.csv` (K001–K010): không còn sót. Mã chuyến, số tiền, hotline, mã giao dịch và số đơn khiếu nại vẫn giữ nguyên. Rà toàn bộ tệp thì thấy một lỗ hổng: họ tên sau mẫu "tôi là [tên], số điện thoại [số]" chưa được che, ví dụ K016, K045, K072 và 8 dòng cùng mẫu khác. Tập dev không có mẫu "tôi là", nên bộ HO_TEN không bắt được. Nhóm không chỉnh theo tập kiểm. Điểm này được ghi lại để bổ sung ví dụ dev rồi sửa bộ nhận diện. Đến lúc đó, bản đã che **chưa** coi là sạch hoàn toàn.

- Nhà khoa học dữ liệu cần nối chat với chuyến theo khách mà không thấy số điện thoại. Toán tử nào làm được, và vì sao `thay` không làm được: Dùng `token`. Token là HMAC-SHA256 tất định của số đã chuẩn hóa, nên cùng một số luôn ra cùng một token, ở chat cũng như ở bảng chuyến nếu bảng đó token hóa bằng cùng khóa. Nhờ vậy hai nguồn nối được với nhau. `thay` biến mọi số thành cùng một nhãn `<SDT>`, nên không còn phân biệt được khách nào với khách nào và không nối được. Đổi lại, token tất định cũng cho phép nối mọi tập dùng chung khóa. Vì thế dữ liệu token hóa vẫn là dữ liệu cá nhân đã giả danh, và chỉ trường thật sự cần nối mới dùng token.
- Ai giữ khóa `CASECO_KHOA_TOKEN` (không phải người nhận dữ liệu), và nhân viên tổng đài được thấy số thật trong trường hợp nào: Khóa nằm trong kho bí mật do custodian quản lý (Data Engineering hoặc Platform/IT Security). Custodian chỉ giữ khóa và chạy tác vụ token hóa. Nhà khoa học dữ liệu, người nhận bản token, không được giữ khóa, để không tự dò ngược hay tự tạo token cho số bất kỳ. Tổng đài viên mặc định làm việc trên bản che. Họ chỉ thấy số thật khi khách mở yêu cầu hỗ trợ (có ticket), trong ca trực, và chỉ cho đúng khách của ticket đó, ví dụ để gọi lại.
- Bản `ket-qua/chat_kiem_da_che.csv` có được dán vào trợ lý AI công cộng không? Trả lời theo lớp dữ liệu của bản đã che: Không. Bản đã che vẫn chứa token SDT, tức dữ liệu cá nhân đã giả danh, liên kết lại được với người thật khi có khóa hoặc bảng khác. Nó còn sót họ tên ở mẫu "tôi là [tên]". Vì vậy bản này vẫn ở lớp MAT, không phải CONG_KHAI, và chỉ được dùng trong môi trường nội bộ của nhóm phân tích. Muốn dùng với AI công cộng thì phải có bản xuất khác: SDT dùng `thay`, đã rà sạch tên, và được xếp lại lớp.

## Chặng 3 · Ma trận truy cập trên 10 yêu cầu

| Yêu cầu | Kết quả máy in | Nhóm có đồng ý không | Nếu không, nhóm sửa gì trong ma trận |
|---|---|---|---|
| Y01 | CẤP · ho_ten **CHE**, so_dien_thoai **CHE** (theo ma trận) | Đồng ý, vì hệ thống tổng đài có nút gọi tự quay số, nên tổng đài viên chỉ cần thông tin đã che để xác nhận với khách hàng, không cần xem toàn bộ dữ liệu cá nhân. Điều kiện co_ticket;trong_ca giúp đảm bảo chỉ truy cập khi có yêu cầu xử lý hợp lệ và đang trong ca làm việc. | Không sửa |
| Y02 | TỪ CHỐI · so_cccd **KHONG**: mục đích 'goi_lai_khach' không nằm trong danh sách cho phép | Đồng ý từ chối, vì Lan chỉ cần gọi lại cho hành khách, không cần xem số CCCD của tài xế. Việc từ chối giúp đảm bảo nguyên tắc đặc quyền tối thiểu và truy cập dữ liệu đúng mục đích. | Không sửa |
| Y03 | CẤP MỘT PHẦN · diem_don_vi_do_kinh_do **KHONG**: mục đích 'huan_luyen_mo_hinh_gia' không nằm trong danh sách cho phép · gia_cuoc_vnd **TONG_HOP** (theo ma trận) | Đồng ý, vì Khoa chỉ cần dữ liệu tổng hợp theo khu vực và khung giờ để huấn luyện mô hình định giá, không cần tọa độ GPS chính xác hay giá cước của từng chuyến. Việc từ chối GPS và chỉ cấp giá cước ở mức TONG_HOP đảm bảo nguyên tắc đặc quyền tối thiểu. Ma trận chỉ cho một mức quyền mỗi ô, nên nhóm giới hạn ô HAN_CHE theo mục đích noi_bang_theo_khach thay vì cấp dư TOKEN cho Y03. Nếu cần dữ liệu vị trí, nhóm đề xuất tạo bảng tổng hợp theo khu vực và khung giờ (lớp NOI_BO) thay vì để Khoa truy cập GPS gốc. | Không sửa |
| Y04 | CẤP · so_dien_thoai **TOKEN**, lich_su_chuyen **TOKEN** (theo ma trận) | Đồng ý, vì mức TOKEN cho phép Khoa nối lịch sử chuyến đi theo từng khách thông qua mã thay thế mà không cần biết số điện thoại thật hay danh tính khách hàng. Mức TONG_HOP không thể nối dữ liệu theo từng khách, còn DAY_DU cấp nhiều quyền hơn mức cần thiết. Lựa chọn này đảm bảo nguyên tắc đặc quyền tối thiểu và phù hợp với chính sách che ở Chặng 2 (SDT dùng `token`). | Không sửa |
| Y05 | CẤP · email **TOKEN**, dong_y_tiep_thi **TOKEN** (theo ma trận) | Đồng ý, vì hệ thống gửi email hộ nên Mai chỉ cần email ở mức TOKEN, không cần biết địa chỉ email thật của khách hàng. Tuy nhiên, do ma trận chỉ áp dụng một mức quyền cho cả lớp MAT, cờ dong_y_tiep_thi cũng bị token hóa, khiến Mai không thể trực tiếp xác định khách nào đã đồng ý. Đây là hạn chế của ma trận khi không hỗ trợ phân quyền theo dòng (Row-Level Security). Vì vậy, hệ thống gửi email phải kiểm tra cờ đồng ý gốc và chỉ gửi cho những khách hàng đã đồng ý tiếp thị. | Không sửa |
| Y06 | CẤP · diem_don_vi_do_kinh_do **TONG_HOP** (theo ma trận) | Đồng ý, vì Mai chỉ cần chọn khu vực để khuyến mãi. Nếu cấp TOKEN hoặc DAY_DU, Mai có thể theo dõi vị trí đón của từng khách và suy ra nơi ở hoặc nơi làm việc của họ. Đây là dữ liệu cá nhân nhạy cảm, nên chỉ cấp mức TONG_HOP để đảm bảo nguyên tắc đặc quyền tối thiểu. Nhóm ghi câu hỏi gửi Pháp chế: Khách đồng ý nhận tiếp thị có được coi là đã đồng ý cho sử dụng dữ liệu vị trí để nhắm mục tiêu quảng cáo không? | Không sửa |
| Y07 | CẤP · anh_cccd **DAY_DU**, so_cccd **DAY_DU** (theo ma trận) | Đồng ý, vì để duyệt hồ sơ, Sơn phải đối chiếu giấy tờ thật nên DAY_DU là mức tối thiểu. Vì đây là quyền mạnh nhất trên lớp HAN_CHE, nhóm khóa chặt bằng điều kiện co_ticket;trong_ca và chỉ cho mục đích duyet_ho_so_tai_xe. | Không sửa |
| Y08 | TỪ CHỐI · khai_bao_suc_khoe **KHONG**: thiếu điều kiện: co_ticket, trong_ca | Đồng ý từ chối, vì Sơn đang ngoài ca và không có ticket. Ngoài ra, kể cả khi có ticket và trong ca, mục đích xep_ca_tai_xe cũng không được phép, vì xếp ca chỉ cần biết tài xế có đủ điều kiện chạy ca hay không, không cần biết chi tiết bệnh lý hoặc thông tin sức khỏe của tài xế. | Không sửa |
| Y09 | TỪ CHỐI · noi_dung_chat **KHONG**: thiếu điều kiện: trong_ca | Đồng ý từ chối. Lan có ticket và mục đích hợp lệ, nhưng đang ngoài ca. Nội dung chat thuộc lớp HAN_CHE, nên điều kiện phải chặt ít nhất bằng lớp MAT, và ngoài ca không có lý do nghiệp vụ để truy cập. Khiếu nại ngoài giờ nên được chuyển cho tổng đài viên đang trong ca làm việc. | Không sửa |
| Y10 | CẤP · doanh_thu_theo_kenh_tuan **TONG_HOP** (theo ma trận) | Đồng ý, vì báo cáo doanh thu theo kênh đã được tổng hợp theo kênh và tuần, không chứa thông tin có thể xác định danh tính cá nhân. Với dữ liệu này, TONG_HOP và DAY_DU cho ra kết quả tương đương nếu giữ nguyên mức tổng hợp, nên nhóm chọn mức thấp hơn để đảm bảo nguyên tắc đặc quyền tối thiểu. Mục đích được giới hạn ở phan_tich_kenh và điều kiện trong_ca. | Không sửa |

- Một chỗ cần tách nhiệm vụ (segregation of duties) trong CaseCo: Sơn không được đồng thời tạo hồ sơ tài xế và tự duyệt hồ sơ đó, vì nếu vậy Sơn có thể tạo hồ sơ giả hoặc bỏ qua sai sót mà không có người kiểm tra độc lập. Vì vậy, nhiệm vụ tạo hồ sơ và duyệt hồ sơ phải do hai người khác nhau đảm nhận.

## Chặng 4 · Lịch lưu giữ

| Việc | Tổng số dòng (từ `kiem_luu_giu.py`) |
|---|---:|
| XOA | 24.119.000 |
| AN_DANH | 202.398.000 |
| LUU_TRU_LANH | 0 |
| GIỮ PHÁP LÝ | 1.989.000 |

- Ba tập có sàn luật vận tải (`chuyen_di`, `du_lieu_gsht`, `hinh_anh_lai_xe`): văn bản, điều, số tháng tối thiểu; và vì sao `diem_gps_tho` không theo sàn GSHT: chuyen_di: Nghị định 158/2024/NĐ-CP (Điều 18 khoản 2 điểm c), tối thiểu 36 tháng. du_lieu_gsht: Thông tư 71/2024/TT-BCA, Điều 11 khoản 5, tối thiểu 12 tháng. hinh_anh_lai_xe: Thông tư 71/2024/TT-BCA, Điều 11 khoản 5, tối thiểu 3 tháng. diem_gps_tho không theo sàn GSHT vì dữ liệu này đến từ ứng dụng tài xế, còn quy định áp dụng cho dữ liệu từ thiết bị giám sát hành trình (GSHT). Nhóm giữ 3 tháng để đối soát lộ trình và xử lý sự cố.
- Tập dữ liệu nhóm chưa chắc căn cứ pháp lý, và câu hỏi gửi Pháp chế: Nhóm chưa chắc về thời hạn lưu giữ ảnh CCCD tài xế vì đây là dữ liệu cá nhân nhạy cảm và mục đích xác minh danh tính có thể đã hoàn thành trước thời hạn đề xuất 6 tháng. Câu hỏi gửi Pháp chế: "Có thể xóa ảnh CCCD tài xế ngay sau khi hoàn tất xác minh danh tính hay không?"
- Vì sao dữ liệu đang giữ pháp lý không được xóa dù đã hết hạn, và ai được gỡ lệnh giữ: Không được xóa vì dữ liệu **chat hỗ trợ, ghi âm tổng đài và dữ liệu GSHT năm 2022** đang cần cho **vụ kiện khách hàng về tai nạn tháng 8/2022 đang xét xử**; nếu xóa thì **sẽ làm mất chứng cứ phục vụ xét xử và có nguy cơ vi phạm nghĩa vụ pháp lý**. Người được gỡ lệnh là **Trưởng ban Pháp chế (do nhóm đề xuất)**, khi **vụ kiện đã kết thúc và không còn nghĩa vụ lưu giữ chứng cứ**.
- Ai ký lệnh xóa, và bằng chứng xóa lưu ở đâu: Owner nghiệp vụ ký lệnh xóa, nhân viên IT được phân quyền chạy lệnh. Bằng chứng gồm mã lệnh xóa, tên tập dữ liệu, số lượng bản ghi đã xóa, thời gian thực hiện, người phê duyệt, người thực hiện và kết quả xóa; lưu ở kho nhật ký kiểm toán có kiểm soát truy cập. Người ký và người chạy phải là hai người khác nhau để đảm bảo phân tách trách nhiệm. Bằng chứng không được chứa lại nội dung dữ liệu cá nhân đã xóa. Đây là quy trình nhóm đề xuất.
- Căn cứ được AI hỗ trợ gợi ý và rà soát: Nghị định 174/2016/NĐ-CP về lưu giữ chứng từ kế toán, Nghị định 158/2024/NĐ-CP về hợp đồng vận tải điện tử, Thông tư 71/2024/TT-BCA về dữ liệu GSHT và hình ảnh người lái xe, Nghị định 333/2026/NĐ-CP về lưu nhật ký hệ thống (thay Nghị định 53/2022/NĐ-CP ở bản nháp). Các căn cứ này vẫn cần được đối chiếu với văn bản gốc và xác nhận bởi Pháp chế.

**Kết luận:** Ai được xem: người có quyền theo ma trận truy cập. Ở dạng nào: tổng hợp, token, che hoặc đầy đủ tùy quyền hạn và mục đích nghiệp vụ. Trong bao lâu: theo lịch lưu giữ đã xây dựng, ngoại trừ dữ liệu đang chịu lệnh giữ pháp lý. Điểm còn yếu: một số căn cứ pháp luật và thời hạn lưu giữ đề xuất chưa được Pháp chế xác nhận.
