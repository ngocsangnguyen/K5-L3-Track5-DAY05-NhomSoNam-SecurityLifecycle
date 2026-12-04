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
| SDT | … | … | … |
| CCCD | … | … | … |
| STK | … | … | … |
| THE | … | … | … |
| HO_TEN | … | … | … |

- Nhà khoa học dữ liệu cần nối chat với chuyến theo khách mà không thấy số điện thoại. Toán tử nào làm được, và vì sao `thay` không làm được: …
- Ai giữ khóa `CASECO_KHOA_TOKEN` (không phải người nhận dữ liệu), và nhân viên tổng đài được thấy số thật trong trường hợp nào: …
- Bản `ket-qua/chat_kiem_da_che.csv` có được dán vào trợ lý AI công cộng không? Trả lời theo lớp dữ liệu của bản đã che: …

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
