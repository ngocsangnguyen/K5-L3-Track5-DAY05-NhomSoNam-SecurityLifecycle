# Checkpoint 1 · Data Governance Charter · NhomSoNam

> Phiếu tự kiểm trước khi nộp Checkpoint 1 (20% điểm khóa học). Mỗi dòng: đường dẫn tới bằng chứng trong fork của nhóm
> (fork Ngày 2, 3, 4 hoặc 5) và một câu nhóm tự đánh giá. Không còn ô "…" trước khi chạy `python3 -m labkit --checkpoint-1`.

| Phần | Bằng chứng (đường dẫn) | Nhóm tự đánh giá (một câu) |
|---|---|---|
| Vai trò và RACI (Ngày 2) | [lab-hoi-dong.md](https://github.com/iat-123/K5-L3-Track5-DAY02-NhomSoNam-GovernanceCouncil/blob/main/ngay-02/lab-hoi-dong.md) | Đã xây dựng RACI với mỗi quyết định có đúng một người chịu trách nhiệm cuối cùng, phân tích hai đề xuất Marketing và đạt 9/10 điểm. |
| Glossary và catalog (Ngày 3) | [thuat-ngu.md](https://github.com/iat-123/K5-L3-Track5-DAY03-NhomSoNam-MetadataCatalog/blob/main/capstone/thuat-ngu.md), [catalog](https://github.com/iat-123/K5-L3-Track5-DAY03-NhomSoNam-MetadataCatalog/blob/main/capstone/catalog/README.md) | Đã xây dựng 11 thuật ngữ nghiệp vụ, catalog dữ liệu có owner, steward, custodian và xác định các trường dữ liệu trọng yếu. |
| Quy tắc chất lượng, SLA, lineage cột (Ngày 4) | [chat-luong](https://github.com/iat-123/K5-L3-Track5-DAY04-2A202603506-TranVanTai-DataQuality/tree/main/capstone/chat-luong) | Đã có 12 quy tắc, SLA 2/24/72 giờ và lineage cột, nhưng chưa đối chiếu được kết quả kiểm tra chất lượng dữ liệu. |
| Phân loại trường (Ngày 5) | ngay-05/phan-loai-truong.csv | Đã phân loại 20 trường dữ liệu theo bốn lớp bảo mật, xác định loại dữ liệu cá nhân, căn cứ pháp lý và owner. |
| Ma trận truy cập (Ngày 5) | ngay-05/ma-tran-truy-cap.csv | Đã xây dựng mô hình RBAC kết hợp ABAC, phân quyền theo vai trò, lớp dữ liệu, điều kiện có ticket và trong ca làm việc. |
| Lịch lưu giữ (Ngày 5) | ngay-05/lich-luu-giu.csv | Đã xây dựng lịch lưu giữ cho 10 tập dữ liệu và quy trình giữ pháp lý, nhưng một số căn cứ và thời hạn vẫn cần Pháp chế xác nhận. |

## Soát chéo owner

Cùng một CDE phải có cùng owner ở mọi nơi. Ghi owner nhóm dùng cho ba CDE ở từng file.

| CDE | RACI (Ngày 2) | Catalog (Ngày 3) | owners.md (Ngày 4) | phan-loai-truong.csv (Ngày 5) | Khớp? |
|---|---|---|---|---|---|
| gia_cuoc_vnd | Trưởng khối Vận hành | Trưởng khối Vận hành | Trưởng khối Vận hành | Trưởng khối Vận hành | Có, khớp cả 4 nguồn |
| trang_thai | Không có quyết định riêng | Trưởng khối Vận hành | Trưởng khối Vận hành | Không có trong 20 trường | Có, khớp giữa 2 nguồn có thông tin |
| tai_xe_id / hồ sơ tài xế | Không có quyết định riêng | Trưởng nhóm Quản lý tài xế | Trưởng nhóm Quản lý tài xế | Trưởng nhóm Quản lý tài xế | Có, khớp giữa 3 nguồn về owner hồ sơ tài xế |

## Điểm yếu nhất nhóm tự thấy

Một số căn cứ pháp lý và thời hạn lưu giữ dữ liệu cá nhân chưa được xác nhận đầy đủ.

Cách sửa: Steward phối hợp với Trưởng ban Pháp chế rà soát căn cứ pháp luật, xác nhận thời hạn lưu giữ và cập nhật `lich-luu-giu.csv` trước ngày 07/12/2026 (thời hạn nhóm đề xuất).
