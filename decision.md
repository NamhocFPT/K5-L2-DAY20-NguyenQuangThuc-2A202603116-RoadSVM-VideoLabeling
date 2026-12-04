# Memo quyết định – nhóm 2A202603116

## Memo (5 dòng)

1. **Nhóm:** 2A202603116 · **Guideline:** v1 (4 form chờ coach duyệt) · **Ngày:** 04/12/2026 · **Dữ liệu:** 10 clip / 200 frame (loại nguồn chưa xác nhận: `sources.csv` thiếu nguồn và giấy phép ở 10/10 clip)
2. **Mẫu kiểm:** 63 nhãn (track, 8 clip riêng) · **lỗi nặng:** 0 (ngoài QCD-25) · **lỗi chính:** 14/63 = **22,2 %** · **lỗi nhẹ:** 2 · **lỗi dữ liệu (QCD):** QCD-25 10/10 clip, QCD-26 1, QCD-27 0
3. **Đồng thuận (2 overlap clip):** F1 0,60 → 0,66 (v05), 0,34 → 0,40 (v06); kappa 0,67 → 0,67, 0,38 → 0,40; ID switch 3 → 0, 1 → 0 (3 cặp đo được ở cả hai vòng); F1 so với team-gold trung bình 0,65
4. **Quyết định: Rework**. Lý do: lỗi chính 22,2 % > 5 % (quy tắc 3). QCD-25 thiếu nguồn ở 10/10 clip (quy tắc 2) cũng giữ lô ở Hold, nên làm lại xong vẫn chưa Release được khi chưa bổ sung nguồn.
5. **Rủi ro còn lại:** 4 form (CR-05, 02, 01, 08) chưa có kết quả duyệt; Round 2 của 3/4 người là áp luật v1 tự động; repo GitHub công khai chứa 200 frame chưa làm mờ (QCD-26).

---

## Áp quy tắc theo thứ tự

| # | Quy tắc | Số liệu | Kết quả |
| --- | --- | --- | --- |
| 1 | Mẫu < 60 nhãn → kiểm thêm | 63 track (v07 4, v08 12, v09 13, v10 11, v11 7, v12 1, v13 9, v14 6) | Đạt |
| 2 | ≥ 1 lỗi nặng → Rework; riêng QCD-25 thiếu thông tin → Hold | QCD-25: 10/10 clip thiếu `video_file`, `source_type`, `url_or_owner`, `licence_or_consent`, `start_time`. Không có lỗi nặng khác | **Hold** |
| 3 | Lỗi chính > 5 % → Rework | 14/63 = 22,2 % | **Rework** |
| 4 | Còn ca chờ coach duyệt → Hold | 4 form chưa gửi hoặc chưa có kết quả; 3 ca `nghi_van` (E08 biển tên đường, phạm vi drivable v08, đèn nhìn nghiêng v14) | Hold |

Quy tắc 3 cho kết quả nặng nhất nên lô ghi **Rework**. Release khi đạt đủ 3 điều kiện: lỗi chính ≤ 5 %, `sources.csv` đủ nguồn, form có kết quả duyệt.

## Lỗi chính theo loại (14)

| Loại lỗi | Số | Mã QC | Track |
| --- | --- | --- | --- |
| `drivable` khoét quanh xe, `occluded` = 0; vạch qua đường bị xe che mà `occluded` = 0 | 5 | QCV-24 | Q01 (v07), Q05 (v08), Q30 (v10), Q56 (v13), Q63 (v14) |
| Đèn đang sáng thấy rõ màu nhưng ghi `unknown`, hoặc màu đổi qua lại | 5 | QCV-22 | Q08, Q12, Q15 (v08); Q23, Q29 (v09) |
| Thiếu thuộc tính hoặc sai lớp | 3 | thuộc tính / lớp | Q02, Q03, Q04 (v07) |
| Bỏ sót vạch sau giao lộ f8–19 | 1 | QCV-24 | Q64 (v09) |

**Theo người gán** (lỗi chính / số track được kiểm):
- Thức (v07, v08): 8/16.
- Nam (v09, v10): 4/24, gồm cả ca bỏ sót.
- HA (v13, v14): 2/15.
- Thắng (v11, v12): 0/8. Thắng vừa là người gán vừa là người kiểm v11, v12, nên cần một người khác kiểm lại.

## Việc làm lại (Rework)

| Người | Clip | Việc |
| --- | --- | --- |
| Thức | v07, v08 | Xuất lại **CVAT for video 1.1** (v07 đang là file dạng ảnh); ghi màu đèn đang sáng (102 nhãn-frame v08); thêm `group` cho biển v07; bỏ lane ở hẻm v07; bật `occluded` |
| Nam | v09, v10 | Ghi màu đèn (88/106 nhãn-frame v09 là `unknown`); thêm vạch f8–19 v09; giữ một phạm vi drivable suốt clip v09; drivable v10 không khoét quanh xe tải |
| HA | v13, v14 | `drivable` không khoét quanh xe, bật `occluded` |
| HA, Thức, Nam | v05, v06 | Tự làm Round 2: mở rộng `drivable` theo CR-05/CR-08 (F1 so với gold: HA v05 0,05; Thức v05 0,00; Nam v05 0,15, v06 0,25) |
| Data lead | 10 clip | Điền nguồn, giấy phép, `start_time` vào `sources.csv` (QCD-25) |
| Guideline owner | – | Gửi 4 form, ghi `cr_id` và kết quả duyệt vào `changelog.md` |
| Cả nhóm | repo | Chuyển repo sang private hoặc gỡ `Data/Frame/`, `contact_sheet.jpg` khỏi GitHub (QCD-26) |

Chi tiết từng nhãn ở `qc2_sheet.csv` (Q01–Q64, D1–D3, G1–G8). Số đồng thuận và cách chốt team-gold ở `iaa_report.md` mục 4–5.
