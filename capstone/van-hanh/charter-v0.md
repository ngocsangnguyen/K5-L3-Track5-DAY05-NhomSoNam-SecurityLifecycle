# Charter quản trị dữ liệu CaseCo · v0 · NhomSoNam

> Charter này lớn dần qua 13 ngày. **Checkpoint 1 (Ngày 5)** chấm bốn mục: Vai trò (RACI Ngày 2), Glossary & catalog (Ngày 3), Lineage và chất lượng dữ liệu (Ngày 4), Phân loại, truy cập và vòng đời (Ngày 5). Chép ba mục đầu từ fork của các ngày trước. Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

### RACI 5 quyết định

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Đổi hệ số cước theo tuyến |  | I | A | C | C | C |  | R |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu theo kênh |  | I | C | A | C | R |  | R |
| Dùng số điện thoại hành khách cho SMS khuyến mãi | I | A | C |  | R | R | C | R |
| Chia sẻ dữ liệu chuyến đi cho đối tác bên ngoài | I | A | C |  | R | C | C | R |
| Mua công cụ catalog 2 tỷ đồng mỗi năm | A | R | C | C | C | C |  | R |

TGĐ tổng giám đốc · CT HĐ chủ tịch hội đồng dữ liệu · TK VH, TK TC trưởng khối Vận hành, Tài chính · MKT trưởng Marketing · Steward steward của mảng · DE trưởng Data Engineering.

RACI áp dụng cho phạm vi hồ sơ tại phiên họp 01/12/2026. Dòng SMS phản ánh việc hồ sơ hiện đang được Hội đồng trả lại để bổ sung. R ở hai dòng MKT-07 bao gồm việc hoàn thiện hồ sơ, kiểm thử và thực hiện quyết định dừng hoặc chặn xuất dữ liệu; chỉ triển khai sử dụng khi có quyết định cho phép. Hai dòng đầu giả định thay đổi trong phạm vi đã giao cho từng owner; nếu thay đổi tiêu chuẩn chung hoặc phát sinh tranh chấp giữa các owner thì phải xem lại thẩm quyền.

Nguồn: [Lab Hội đồng Ngày 2](https://github.com/iat-123/K5-L3-Track5-DAY02-NhomSoNam-GovernanceCouncil/blob/main/ngay-02/lab-hoi-dong.md).

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): Chủ tịch hội đồng dữ liệu. Steward dữ liệu doanh thu lo việc hằng ngày, từng bảng thì có owner riêng trong catalog.
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ python3 -m labkit): đầu buổi 0/11, cuối buổi 11/11, đo ngày 2026-12-02. Mô tả mới là nhóm tự duyệt, chưa qua steward từng khối.
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): đến 2027-03-02, 100% bảng trong pipeline doanh thu và tài xế đủ cả ba, mô tả do steward khối duyệt. Kèm theo: mỗi tháng lấy ngẫu nhiên 5 mô tả kiểm lại với SQL, phải đúng ít nhất 4/5.
- Quy tắc mô tả do AI viết: chỉ được làm bản nháp, gắn nhãn chưa duyệt và không tính vào độ phủ cho tới khi steward duyệt. Không đưa giá trị thật của cột có dữ liệu cá nhân vào prompt. Cột tiền/đơn vị (so_tien, gia_cuoc_vnd) thì steward phải tự xem dữ liệu trước khi duyệt, vì bảng thanh_toan có cả VND lẫn nghìn đồng.
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): ai cũng đề xuất được -> steward viết đủ sự kiện, thời gian, nguồn, không tính (Nháp) -> lấy ý kiến các khối dùng trong 5 ngày làm việc (Góp ý) -> người duyệt ký (Đã duyệt, có phiên bản + ngày hiệu lực). Một khối dùng thì trưởng khối ký, nhiều khối dùng thì Chủ tịch hội đồng dữ liệu ký. Đổi định nghĩa thì lên phiên bản, bản cũ chuyển Ngừng dùng và ghi chú lên số liệu cũ.
- Nhịp rà lại catalog và glossary: catalog rà hằng tháng và mỗi lần có SQL mới (chạy lại lineage.py --ghi, bảng mới phải vào catalog trong 5 ngày làm việc). Glossary rà mỗi quý, riêng thuật ngữ trên dashboard ban điều hành rà hằng tháng.
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: điền mô tả hàng loạt cho đủ ô (chỉ tính mô tả đã duyệt + kiểm mẫu 4/5); ghi phòng ban hay DE làm owner cho đủ (labkit chặn, steward rà); bỏ bớt bảng khó ra khỏi catalog cho tỷ lệ đẹp (mẫu số lấy từ lineage tự động và danh sách bảng thật, không lấy từ catalog).

Nguồn: [Charter Ngày 3](https://github.com/iat-123/K5-L3-Track5-DAY03-NhomSoNam-MetadataCatalog/blob/main/capstone/van-hanh/charter-v0.md).

## Lineage và chất lượng dữ liệu

- Owner chương trình chất lượng dữ liệu (chức danh): Trưởng khối Vận hành
- CDE trọng yếu và số quy tắc của mỗi CDE (theo `capstone/chat-luong/quy-tac-cde.md`): `chuyen_di.gia_cuoc_vnd` 2 (DQ-R01, DQ-R02); `chuyen_di.trang_thai` 2 (DQ-R03, DQ-R04); `chuyen_di.tai_xe_id` 2 (DQ-R05, DQ-R06); `thanh_toan.so_tien` 1 (DQ-R07); `thanh_toan.don_vi` 1 (DQ-R08); `chuyen_di.kenh` 1 (DQ-R09); `chuyen_di.ghi_nhan_luc` 1 (DQ-R10); `chuyen_di.chuyen_id` 1 (DQ-R11); `chuyen_di.ket_thuc_luc` 1 (DQ-R12)
- Mức sự cố 1/2/3 và SLA khoanh vùng (theo `capstone/chat-luong/sla.csv`): mức 1 = 2 giờ, mức 2 = 24 giờ, mức 3 = 72 giờ
- Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: DQ-R08 chặn vì sai đơn vị thường dính cả một lô dữ liệu, làm doanh thu lệch cả nghìn lần nên báo cáo không dùng được. DQ-R09 và DQ-R10 chỉ cảnh báo vì tổng tiền vẫn đúng, chỉ lệch cách chia theo kênh hoặc về muộn, sửa sau được; nếu cách ly thì tổng doanh thu lại bị thiếu. Các quy tắc còn lại cách ly vì dòng lỗi tách riêng được, phần còn lại vẫn đúng và dùng được.
- Lineage cột và thay đổi nguồn nguy hiểm nhất: [lineage-cot.md](https://github.com/iat-123/K5-L3-Track5-DAY04-2A202603506-TranVanTai-DataQuality/blob/main/capstone/chat-luong/lineage-cot.md); nguy hiểm nhất là `thanh_toan.so_tien` bị ghi theo nghìn đồng, làm sai `doanh_thu_theo_kenh.doanh_thu_vnd`
- Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: 14 ngày ([hop-dong-chat-luong.md](https://github.com/iat-123/K5-L3-Track5-DAY04-2A202603506-TranVanTai-DataQuality/blob/main/capstone/chat-luong/hop-dong-chat-luong.md))
- Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt), ví dụ `so_tien` bị ghi theo nghìn đồng (74000 thành 74):
  - 1: phòng ngừa ở nguồn bằng cách hệ thống thanh toán kiểm tra `so_tien` phải gần bằng `gia_cuoc_vnd` ngay lúc ghi, cộng hợp đồng bắt báo trước 14 ngày khi đổi đơn vị.
  - 10: nếu lỗi vào kho, phải tìm các dòng bị ghi theo nghìn đồng, sửa lại, chạy lại bước 2 và bước 3, rồi xuất lại báo cáo, mất khoảng một ngày công của Data Engineering và Steward.
  - 100: nếu lỗi lọt tới dashboard, Giám đốc Kinh doanh thấy doanh thu kênh tụt mạnh và cắt nhầm ngân sách của kênh đó, Tài chính đối soát và trả tiền đối tác sai, sau đó phải điều chỉnh lại sổ sách.
- Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): AI chỉ nháp, ngưỡng luôn ghi "đề xuất"; người làm chốt ngưỡng, mức và hành động; owner chỉ lấy từ `owners.md`; mỗi thẻ ghi dòng **Nguồn** nói rõ AI nào nháp, ai chốt. Với sự cố, AI dừng ở chỗ "chưa đủ dữ kiện", và người làm duyệt nguyên nhân gốc trước khi đóng.
- Nhịp rà quy tắc và ngưỡng: rà định kỳ hằng quý, và rà ngay sau mỗi sự cố mức 1 để xem ngưỡng có cần chỉnh không

Nguồn: [Charter Ngày 4](https://github.com/iat-123/K5-L3-Track5-DAY04-2A202603506-TranVanTai-DataQuality/blob/main/capstone/van-hanh/charter-v0.md).

## Phân loại, truy cập và vòng đời

- Bốn lớp dữ liệu và quy tắc xử lý tối thiểu (lưu, truyền, chia sẻ, dán vào công cụ AI), theo [bảng phân loại](../../ngay-05/phan-loai-truong.csv):
  - CONG_KHAI: Được lưu, truyền, chia sẻ và dán vào AI tự do.
  - NOI_BO: Lưu trên hệ thống nội bộ, truyền qua kênh bảo mật, chỉ chia sẻ nội bộ, chỉ sử dụng AI được công ty phê duyệt.
  - MAT: Lưu và truyền có mã hóa, chỉ chia sẻ cho người được cấp quyền, không dán dữ liệu gốc vào AI, không dán bản đã che hoặc token hóa vào AI công cộng.
  - HAN_CHE: Lưu và truyền có mã hóa, kiểm soát truy cập nghiêm ngặt, chia sẻ phải được phê duyệt, không dán dữ liệu gốc vào AI, không dán bản đã che hoặc token hóa vào AI công cộng.
- Cách lớp nội bộ khớp với phân loại pháp lý: Dữ liệu cá nhân cơ bản thường xếp lớp MAT, nhạy cảm xếp lớp HAN_CHE. Ngoại lệ: `so_cccd` là dữ liệu cơ bản nhưng xếp HAN_CHE; `gia_cuoc_vnd` là dữ liệu cơ bản nhưng xếp NOI_BO. Dữ liệu quan trọng, cốt lõi: đánh giá theo tiêu chí pháp luật riêng, không mặc định đồng nhất với dữ liệu cá nhân nhạy cảm; đề xuất bảo vệ ở lớp HAN_CHE.
- Duyệt phân loại một trường mới: Owner nghiệp vụ duyệt, trong 5 ngày làm việc.
- Mô hình truy cập: RBAC kết hợp ABAC, theo [ma trận truy cập](../../ngay-05/ma-tran-truy-cap.csv). Ví dụ điều kiện ABAC: tổng đài viên chỉ được xem dữ liệu Mật ở dạng CHE khi có ticket (`co_ticket`) và đang trong ca làm việc (`trong_ca`).
- Duyệt cấp quyền vào dữ liệu Hạn chế: Owner nghiệp vụ duyệt, sau khi lấy ý kiến Trưởng ban Pháp chế; rà quyền mỗi 3 tháng.
- Kỹ thuật bảo vệ cho từng lớp (khi lưu / khi hiển thị / khi đưa sang phân tích):
  - CONG_KHAI: Lưu thông thường / hiển thị đầy đủ / phân tích trực tiếp.
  - NOI_BO: Mã hóa / hiển thị theo quyền / tổng hợp.
  - MAT: Mã hóa / che dữ liệu theo quyền / token hóa hoặc tổng hợp.
  - HAN_CHE: Mã hóa và kiểm soát truy cập nghiêm ngặt / che hoặc hiển thị theo quyền được duyệt / token hóa hoặc tổng hợp.
- Khóa token và khóa mã hóa: do bộ phận An toàn thông tin giữ, ở hệ thống quản lý khóa bảo mật (KMS), tách khỏi dữ liệu và mã nguồn.
- Lưu giữ và tiêu hủy theo [lịch lưu giữ](../../ngay-05/lich-luu-giu.csv): Owner nghiệp vụ ký lệnh xóa; bằng chứng lưu ở kho nhật ký kiểm toán có kiểm soát truy cập; Trưởng ban Pháp chế đặt hoặc gỡ lệnh giữ.
- Câu hỏi đang chờ Pháp chế: Có thể xóa ảnh CCCD tài xế ngay sau khi hoàn tất xác minh danh tính hay không?

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.
