# Lab Day 20 · Xưởng nhãn video Road/SVM – nhóm 2A202603116

Thành viên: Nguyễn Quang Thức (2A202603116), Nguyễn Hoài Nam (2A202603186), Nguyễn Quốc Thắng (2A202603158), Đỗ Hoàng Anh (2A202603187). Phân vai: `TEAM.md`.

## Gói nộp (theo mục 7 của đề)

| Yêu cầu | File | Ghi chú |
| --- | --- | --- |
| `sources.csv`, `contact_sheet.jpg`, `frames/` | `sources.csv`, `contact_sheet.jpg`, `Data/Frame/v05…v14/` | 10 clip × 20 frame, rộng 1280 px. 9 clip YouTube (giấy phép, start_time chưa xác minh); v12 từ TikTok không rõ chủ → đề xuất loại (QCD-25) |
| `guideline_v0.pdf`, `guideline_v1.pdf`, `changelog.md` | cùng tên | v1: 8 thay đổi, mỗi dòng ghi mã form |
| `cvat_export/` | `cvat_export/` | CVAT for video 1.1. Overlap: `v05_ann1…4`, `v06_ann1…4` + `v05_gold`, `v06_gold`. Clip riêng: `v07…v14` (bản sau rework) |
| `iaa_report.md` | cùng tên | Đồng thuận v0 và v1, cách chốt team-gold, F1 từng người so với gold |
| `prelabel_report.md` | cùng tên | Model, giữ / sửa / xoá / bỏ sót, 3 chỗ model bỏ sót |
| `edge_cases.csv` + mã form | `edge_cases.csv`, `cr_forms_submit.md`, `cr_evidence/` | 17 ca. 4 form nộp trong repo (lớp không có link Google Form) |
| `qc2_sheet.csv`, `decision.md` | `qc2_sheet.csv` (lần 2), `qc2_sheet_lan1.csv` (lần 1), `decision.md` | Lần 1: lỗi chính 22,2 % → Rework. Lần 2: 0 % → Hold vì thiếu nguồn |
| `present.pdf` | cùng tên | 5 slide, ảnh đã làm mờ hoặc chỉ cắt vùng biển |

`annN` theo cột STT trong `TEAM.md`: ann1 = Thức, ann2 = Nam, ann3 = Thắng, ann4 = Hoàng Anh.

## Số liệu chính

| Chỉ số | v05 v0 → v1 | v06 v0 → v1 |
| --- | --- | --- |
| F1 micro (6 cặp) | 0,60 → 0,67 | 0,34 → 0,39 |
| kappa trung bình | 0,67 → 0,83 | 0,38 → 0,56 |
| ID switch (3 cặp đo được) | 3 → 0 | 1 → 0 |
| Flicker (4 người) | 3 → 0 | 1 → 1 |

F1 so với team-gold: trung bình nhóm 0,65. Quyết định: **Hold** (QCD-25).

## Thư mục khác

- `Data/Label/Round1/`: nhãn Round 1 gốc của từng người; `Round1/thang/qc_crosscheck_thang.csv` là phiếu kiểm chéo Round 1.
- `Data/Label/Round2/`, `Data/Label/Rework/`: nguồn của `cvat_export/`. Cách làm ghi trong README của từng thư mục.
- `labels/`: pre-label của model. `cvat/labels_v0.json`: cấu hình nhãn CVAT.
- `retro.md`: nháp 3 câu retro của nhóm.
