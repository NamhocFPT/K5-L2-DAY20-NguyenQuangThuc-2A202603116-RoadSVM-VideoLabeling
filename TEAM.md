# TEAM – Lab Day 20 · Xưởng nhãn video Road/SVM

**Nhóm:** 2A202603116
**Ngày:** 04/12/2026
**Repo:** K5-L2-DAY20-NguyenQuangThuc-2A202603116-MOTTracking

## 1. Thành viên và vai trò

| STT | Họ và tên | MSSV | Vai Round 1 | Vai Round 2 (đổi vai) |
| --- | --- | --- | --- | --- |
| 1 | Nguyễn Quang Thức | 2A202603116 | Guideline owner + Annotator | Reviewer |
| 2 | Nguyễn Hoài Nam | 2A202603186 | Data lead + Annotator | Guideline owner |
| 3 | Nguyễn Quốc Thắng | 2A202603158 | Reviewer + Annotator | Annotator |
| 4 | Đỗ Hoàng Anh | 2A202603187 | Annotator | Data lead + Annotator |

**Mô tả vai**

- **Data lead:** giữ `sources.csv`, frame và task CVAT; trả lời coach về nguồn và giấy phép.
- **Annotator:** kiểm và sửa pre-label trên 2 overlap clip (làm độc lập, không trao đổi đến Task 5) và 2 clip riêng.
- **Reviewer:** kiểm chéo clip của người khác theo mã QC, chốt team-gold cho overlap clip, chạy QA mẫu ở Task 6.
- **Guideline owner:** giữ `guideline_v0.md` / v1 và `changelog.md`, gửi form đề xuất, quản lý tên file và thư mục.

## 2. Dữ liệu (10 clip × 20 frame)

Frame nằm trong `raw/Frame/vXX/vXX_frame00.jpg … vXX_frame19.jpg` (1280 px, 5 fps, 4 s liên tục).

| Clip | Loại cảnh | Điều kiện | Ghi chú | Overlap |
| --- | --- | --- | --- | --- |
| v05 | vạch rõ | ngày | New York | **yes** |
| v06 | giao lộ có đèn | ngày | TP.HCM, nhiều xe máy | **yes** |
| v07 | hẻm / không vạch | ngày | Hà Nội, thấy táp-lô xe | |
| v08 | giao lộ có đèn | ngày | Wilmington, chữ in đè 2 góc | |
| v09 | vạch rõ | ngày | Wilmington (cùng video v08), chữ in đè | |
| v10 | nhiều biển | ngày | cao tốc I-295, chữ in đè | |
| v11 | vạch rõ | đêm | cao tốc, ít đối tượng | |
| v12 | hẻm / không vạch | ngày | chợ Việt Nam, video gốc 476p | |
| v13 | nhiều biển | đêm, mưa | TP.HCM, cần gạt nước che | |
| v14 | giao lộ có đèn | đêm | Hà Nội, xe máy che nhiều | |

## 3. Chia clip (Round 1)

| STT | Thành viên | MSSV | Overlap (cả 4 người, làm riêng) | Clip riêng |
| --- | --- | --- | --- | --- |
| 1 | Nguyễn Quang Thức | 2A202603116 | v05, v06 | v07, v08 |
| 2 | Nguyễn Hoài Nam | 2A202603186 | v05, v06 | v09, v10 |
| 3 | Nguyễn Quốc Thắng | 2A202603158 | v05, v06 | v11, v12 |
| 4 | Đỗ Hoàng Anh | 2A202603187 | v05, v06 | v13, v14 |

Overlap clip: mỗi người làm trên task CVAT riêng (`v05_ann1` … `v05_ann4`, `v06_ann1` … `v06_ann4`), không xem bài nhau trước Task 5.
Số thứ tự annotator (`annN`) theo cột STT ở bảng trên.

## 4. Công việc theo từng task

| Giờ | Task | Người phụ trách | Việc cần làm | Đầu ra | Xong |
| --- | --- | --- | --- | --- | --- |
| 09:40–10:05 | Task 0 · Dữ liệu | Nguyễn Hoài Nam | Cắt 10 × 20 frame, điền `sources.csv` (nguồn, giấy phép), tạo task CVAT (overlap: mỗi người 1 task) | `raw/Frame/`, `sources.csv`, contact sheet, task CVAT | [~] thiếu nguồn trong sources.csv |
| 10:05–10:20 | Task 1 · Guideline v0 | Nguyễn Quang Thức + cả nhóm | Chốt lớp, 5 quy tắc video, vùng không gán (chữ in đè v08–v10, táp-lô v07, cần gạt v13); mỗi người gán thử 1 frame | `guideline_v0.md`, `edge_cases.csv` ≥ 3 dòng | [x] |
| 10:20–10:35 | Task 2 · Pre-label | Nguyễn Hoài Nam + Đỗ Hoàng Anh | Chạy notebook YOLO trên 1 clip giao lộ, xem 10 track đầu, đếm giữ / sửa / xoá / bỏ sót, ghi 3 chỗ model bỏ sót | `prelabel_report.md`, `labels/*.xml` | [x] |
| 10:35–11:05 | Task 3 · Round 1 | Cả 4 người | Làm v05, v06 trước (không trao đổi), rồi 2 clip riêng; keyframe + nội suy; export CVAT for video 1.1 | `cvat_export/vXX_annN.xml`, `cvat_export/vXX.xml` | [x] |
| 10:35–11:05 | Task 3 · Kiểm chéo | Nguyễn Quốc Thắng | Xong phần mình thì kiểm clip riêng của người khác, ghi lỗi theo mã QC | ghi chú lỗi QC | [x] |
| 11:05–11:20 | Task 4 · Đồng thuận v0 | Nguyễn Quốc Thắng + Đỗ Hoàng Anh | Chạy `iaa_video` trên v05, v06: F1, độ lệch vạch, kappa, ID switch, flicker; chọn 3 chỗ thấp nhất | `iaa_report.md` (v0) | [x] |
| 11:30–11:50 | Task 5 · Bất đồng + guideline v1 | Nguyễn Quang Thức + cả nhóm | Phân loại A/B/C/D, ghi ≥ 5 edge case, gửi ≥ 3 form, cập nhật v1 | `edge_cases.csv`, mã form, `guideline_v1`, `changelog.md` | [x] |
| 11:50–12:10 | Task 6 · Round 2 + QA | Theo vai Round 2 (Reviewer: Nguyễn Quang Thức) | Sửa track theo v1, chốt team-gold, đo lại đồng thuận v1, QA ≥ 60 nhãn (Phiếu QC 2 + QCD-25…27), quyết định | `iaa_report.md` (v1), `cvat_export/vXX_gold.xml`, `qc2_sheet.csv`, `decision.md` | [x] |
| 12:10–12:20 | Task 7 · Slide | Nguyễn Hoài Nam + Nguyễn Quang Thức | Điền 5 slide; ảnh đã làm mờ biển số, mặt người | `present.pdf` | [x] |
| 12:20–12:50 | Present | 1 người nói, 1 bấm slide, 1 canh giờ | Xung phong sớm (+4 điểm) | – | [ ] |
| 12:50–13:00 | Nộp bài | Nguyễn Hoài Nam | Kiểm đủ gói nộp; mỗi người làm exit ticket + retro | thư mục nộp | [x] |

## 5. Quy tắc làm việc

1. Mọi quyết định về quy tắc gán nhãn phải ghi lại; không sửa guideline bằng lời, mọi thay đổi đi qua form.
2. Mọi kết luận phải có số liệu cụ thể.
3. Overlap clip (v05, v06) làm độc lập, không xem bài nhau trước Task 5.
4. Đặt tên file export: `vXX_annN.xml` (overlap), `vXX.xml` (clip riêng), `vXX_gold.xml` (team-gold).
5. Trước khi làm: `git pull origin main`. Video gốc không đưa lên GitHub.
