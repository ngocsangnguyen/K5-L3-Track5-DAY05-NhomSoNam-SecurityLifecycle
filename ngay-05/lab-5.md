# Lab 5 · Ai được xem, ở dạng nào, trong bao lâu · Nhóm …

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

Kết quả chạy `python scripts/quet_pii.py --tap kiem --che` (khóa đặt qua biến môi trường, không ghi vào repo): 180 tin, 217 phát hiện, ngưỡng 0.5. Rà 10 dòng đầu của `ket-qua/chat_kiem_da_che.csv` (K001–K010): không còn sót. Mã chuyến, số tiền, hotline, mã giao dịch và số đơn khiếu nại vẫn giữ nguyên. Rà toàn bộ tệp thì thấy một lỗ hổng: họ tên sau mẫu "tôi là …, số điện thoại …" chưa được che, ví dụ K016, K045, K072 và 8 dòng cùng mẫu khác. Tập dev không có mẫu "tôi là", nên bộ HO_TEN không bắt được. Nhóm không chỉnh theo tập kiểm. Điểm này được ghi lại để bổ sung ví dụ dev rồi sửa bộ nhận diện. Đến lúc đó, bản đã che **chưa** coi là sạch hoàn toàn.

- Nhà khoa học dữ liệu cần nối chat với chuyến theo khách mà không thấy số điện thoại. Toán tử nào làm được, và vì sao `thay` không làm được: Dùng `token`. Token là HMAC-SHA256 tất định của số đã chuẩn hóa, nên cùng một số luôn ra cùng một token, ở chat cũng như ở bảng chuyến nếu bảng đó token hóa bằng cùng khóa. Nhờ vậy hai nguồn nối được với nhau. `thay` biến mọi số thành cùng một nhãn `<SDT>`, nên không còn phân biệt được khách nào với khách nào và không nối được. Đổi lại, token tất định cũng cho phép nối mọi tập dùng chung khóa. Vì thế dữ liệu token hóa vẫn là dữ liệu cá nhân đã giả danh, và chỉ trường thật sự cần nối mới dùng token.
- Ai giữ khóa `CASECO_KHOA_TOKEN` (không phải người nhận dữ liệu), và nhân viên tổng đài được thấy số thật trong trường hợp nào: Khóa nằm trong kho bí mật do custodian quản lý (Data Engineering hoặc Platform/IT Security). Custodian chỉ giữ khóa và chạy tác vụ token hóa. Nhà khoa học dữ liệu, người nhận bản token, không được giữ khóa, để không tự dò ngược hay tự tạo token cho số bất kỳ. Tổng đài viên mặc định làm việc trên bản che. Họ chỉ thấy số thật khi khách mở yêu cầu hỗ trợ (có ticket), trong ca trực, và chỉ cho đúng khách của ticket đó, ví dụ để gọi lại.
- Bản `ket-qua/chat_kiem_da_che.csv` có được dán vào trợ lý AI công cộng không? Trả lời theo lớp dữ liệu của bản đã che: Không. Bản đã che vẫn chứa token SDT, tức dữ liệu cá nhân đã giả danh, liên kết lại được với người thật khi có khóa hoặc bảng khác. Nó còn sót họ tên ở mẫu "tôi là …". Vì vậy bản này vẫn ở lớp MAT, không phải CONG_KHAI, và chỉ được dùng trong môi trường nội bộ của nhóm phân tích. Muốn dùng với AI công cộng thì phải có bản xuất khác: SDT dùng `thay`, đã rà sạch tên, và được xếp lại lớp.

## Chặng 3 · Ma trận truy cập trên 10 yêu cầu

| Yêu cầu | Kết quả máy in | Nhóm có đồng ý không | Nếu không, nhóm sửa gì trong ma trận |
|---|---|---|---|
| Y01 | … | … | … |
| Y02 | … | … | … |
| Y03 | … | … | … |
| Y04 | … | … | … |
| Y05 | … | … | … |
| Y06 | … | … | … |
| Y07 | … | … | … |
| Y08 | … | … | … |
| Y09 | … | … | … |
| Y10 | … | … | … |

- Một chỗ cần tách nhiệm vụ (segregation of duties) trong CaseCo: …

## Chặng 4 · Lịch lưu giữ

| Việc | Tổng số dòng (từ `kiem_luu_giu.py`) |
|---|---:|
| XOA | … |
| AN_DANH | … |
| LUU_TRU_LANH | … |
| GIỮ PHÁP LÝ | … |

- Ba tập có sàn luật vận tải (`chuyen_di`, `du_lieu_gsht`, `hinh_anh_lai_xe`): văn bản, điều, số tháng tối thiểu; và vì sao `diem_gps_tho` không theo sàn GSHT: …
- Tập dữ liệu nhóm chưa chắc căn cứ pháp lý, và câu hỏi gửi Pháp chế: …
- Vì sao dữ liệu đang giữ pháp lý không được xóa dù đã hết hạn, và ai được gỡ lệnh giữ: …
- Ai ký lệnh xóa, và bằng chứng xóa lưu ở đâu: …

**Kết luận:** …
