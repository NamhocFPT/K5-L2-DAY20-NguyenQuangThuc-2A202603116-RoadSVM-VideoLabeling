# Memo quyết định – nhóm 2A202603116

## Memo (5 dòng)

1. **Nhóm:** 2A202603116 · **Guideline:** v1 (nhóm chốt áp dụng; 4 form nộp trong repo do không có link Google Form) · **Ngày:** 04/12/2026 · **Dữ liệu:** 10 clip / 200 frame (9 clip YouTube, giấy phép chưa xác minh; v12 lấy từ TikTok không rõ chủ → loại, lô bàn giao còn 9 clip / 180 frame)
2. **Mẫu kiểm:** 62 nhãn (track, 8 clip riêng, sau rework) · **lỗi nặng:** 0 (ngoài QCD-25) · **lỗi chính:** 0/62 = **0 %** (lần 1, trước rework: 14/63 = 22,2 %) · **lỗi nhẹ:** 3 · **lỗi dữ liệu (QCD):** QCD-25 10/10 clip, QCD-26 1, QCD-27 0
3. **Đồng thuận (2 overlap clip):** F1 0,60 → 0,67 (v05), 0,34 → 0,39 (v06); kappa 0,67 → 0,83, 0,38 → 0,56; ID switch 3 → 0, 1 → 0 (3 cặp đo được ở cả hai vòng); F1 so với team-gold trung bình 0,65
4. **Quyết định: Hold**. Lý do: loại v12 vì nguồn TikTok không rõ chủ (QCD-25 nặng); 9 clip còn lại có URL YouTube nhưng giấy phép chưa xác minh (QCD-25, quy tắc 2). Lỗi chính đã giảm từ 22,2 % xuống 0 % sau rework, nên không còn lý do Rework. Điền xong nguồn hợp lệ thì chuyển sang Release.
5. **Rủi ro còn lại:** form được coach xác nhận sau hạn, nếu bị Reject thì phải sửa lại nhãn theo quy tắc cũ; lần kiểm thứ hai do chính lead (người làm rework) thực hiện, cần Reviewer Round 2 (Thức) kiểm độc lập; `drivable` của HA, Thức, Nam chưa vẽ lại theo CR-05; repo GitHub công khai chứa 200 frame chưa làm mờ (QCD-26).

---

## Áp quy tắc theo thứ tự (lần kiểm thứ hai)

| # | Quy tắc | Số liệu | Kết quả |
| --- | --- | --- | --- |
| 1 | Mẫu < 60 nhãn → kiểm thêm | 62 track (v07 3, v08 12, v09 13, v10 11, v11 7, v12 1, v13 9, v14 6) | Đạt |
| 2 | ≥ 1 lỗi nặng → Rework; riêng QCD-25 thiếu thông tin → Hold | QCD-25 nặng ở v12 (TikTok không rõ chủ, nguồn không được dùng) → loại clip v12. 9 clip còn lại: URL YouTube có, `licence_or_consent`, `start_time` chưa xác minh → Hold | **Hold** |
| 3 | Lỗi chính > 5 % → Rework | 0/62 = 0 % | Đạt |
| 4 | Còn ca chờ coach duyệt → Hold | Không có coach ngoài giờ học (23h, hạn 0h): lead chốt áp dụng v1, 4 form nộp trong `cr_forms_submit.md` (không có link Google Form). 5 ca `nghi_van` (biển tên đường E08 × 2, phạm vi drivable v07, v08, đèn nhìn nghiêng v14) xử lý theo v1, ghi trong `qc2_sheet.csv` | Nhóm tự quyết, không chặn |

**Release khi:** `sources.csv` đủ nguồn hợp lệ. Nếu sau này coach Reject form nào thì sửa lại nhãn liên quan và kiểm lại.

## Lần kiểm thứ nhất → Rework → lần kiểm thứ hai

| | Lần 1 (`qc2_sheet_lan1.csv`, nhãn Round 1) | Lần 2 (`qc2_sheet.csv`, `Data/Label/Rework/`) |
| --- | --- | --- |
| Mẫu | 63 track | 62 track (v07 bỏ 1 lane sai lớp) |
| `drivable` khoét quanh xe, `occluded` = 0 | 5 | 0 |
| Đèn sáng rõ màu nhưng ghi `unknown`, hoặc flicker | 5 | 0 |
| Thiếu thuộc tính, sai lớp (v07) | 3 | 0 |
| Bỏ sót vạch v09 f8–19 | 1 | 0 (thêm 4 track vạch f17–19) |
| **Lỗi chính** | **14 (22,2 %) → Rework** | **0 (0 %)** |
| Lỗi nhẹ | 2 | 3 (phạm vi drivable nhảy ở v09, v14; biển trạm xe buýt 1 frame v09) |

## Đã làm trong rework

Các sửa đổi chỉ dùng hình vẽ của chính người gán; script và số đếm ở `Data/Label/Rework/README.md`.

| Clip | Người gán | Đã sửa |
| --- | --- | --- |
| v07 | Thức | Xuất CVAT for video 1.1 (có track); xoá lane ở hẻm; biển `prohibitory`, `auxiliary`; `drivable` bật `occluded` 8 frame |
| v08 | Thức | 58 nhãn-frame đèn `unknown` → `green`; `occluded`: crosswalk 6, lane 9, drivable 11 nhãn-frame |
| v09 | Nam | 38 nhãn-frame màu đèn (hết flicker); thêm 4 track vạch f17–19 |
| v10 | Nam | `drivable` bù vùng khoét 16 frame, `occluded` 20 frame |
| v12 | Thắng | `drivable` bù vùng người đứng trên lòng đường 20 frame |
| v13, v14 | HA | `drivable` bù vùng dưới xe (20 / 16 frame), `occluded` 20 frame; v14 lane `occluded` 5 |

## Còn phải làm để Release

| Người | Việc |
| --- | --- |
| Data lead (HA theo vai Round 2) | Điền nguồn, giấy phép, `start_time` vào `sources.csv` (QCD-25) |
| Guideline owner (Nam theo vai Round 2) | Gửi 4 form, ghi `cr_id` và kết quả duyệt vào `changelog.md`, `cr_forms_submit.md` |
| Reviewer (Thức theo vai Round 2) | Kiểm độc lập `qc2_sheet.csv` |
| HA, Thức, Nam | Vẽ lại phạm vi `drivable` theo CR-05 ở v05, v06; Nam gán biển v06 |
| Chủ repo | Chuyển repo sang private (QCD-26) |
