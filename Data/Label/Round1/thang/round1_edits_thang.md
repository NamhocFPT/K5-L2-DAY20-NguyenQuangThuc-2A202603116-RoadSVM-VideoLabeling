# Round 1 – Danh sách track đã sửa (Nguyễn Quốc Thắng, MSSV 2A202603158, ann3)

**Pre-label:** ghép 4 model (Mask2Former-Mapillary, SegFormer-Cityscapes, YOLOP, YOLO11x), bỏ phiếu giữa các model.
**Lớp nộp:** chỉ 5 lớp của `guideline_v0.md` (drivable, lane, traffic_light, traffic_sign, crosswalk). Các track `road_curb`, `road_text`, `road_arrow` đã bỏ.
**Kiểm tự động (QCV-21…24):** 0 lỗi ở cả 3 file.

## Tổng hợp giữ / sửa / xoá / bỏ sót (so với pre-label của model)

| Clip | Track pre-label (5 lớp) | Giữ | Sửa | Xoá | Bỏ sót (vẽ thêm) | Track nộp |
| --- | --- | --- | --- | --- | --- | --- |
| v05 | 27 | 9 | 5 | 13 | 0 | 14 |
| v06 | 18 | 12 | 1 | 5 | 1 | 14 |
| v11 | 13 | 1 | 5 | 7 | 1 | 7 |
| v12 | 1 | 0 | 1 | 0 | 0 | 1 |

## v05 (overlap, đại lộ New York, ngày)

| Track | Sửa gì | Lý do |
| --- | --- | --- |
| lane (vạch liền phải) | Thêm keyframe f16–19 | Model gán nhầm sang track khác ở f19 (nhảy 464 px) |
| lane (vạch sát dải chắn trái) | Nối 2 track (f0–3 + f8–18) thành 1 ID | Bị taxi che f4–7 nên bị tách ID |
| lane ×2 | Xoá | Là chữ "BUS ONLY" trên mặt đường, không phải vạch |
| traffic_light (đèn lớn góc trên trái) | Nối 2 track thành 1 | Tách ID khi đèn đi ra khỏi mép trên |
| traffic_light ×2 | Xoá | Box trùng với đèn khác cùng vị trí |
| traffic_sign ×6 | Xoá | Giấy phép thi công, cột quảng cáo trạm xe buýt, hộp đèn trên nóc taxi, 2 biển trạm xe đạp công cộng, box trên đám người đi bộ |
| traffic_sign (biển trắng dưới biển tên đường) | Nối 2 track; group → unknown | Tách ID; chữ quá nhỏ để xác định nhóm |
| traffic_sign (biển nhỏ trên cột, f11–19) | group warning → unknown | Không đọc rõ nhóm biển |

## v06 (overlap, giao lộ có đèn TP.HCM, ngày)

| Track | Sửa gì | Lý do |
| --- | --- | --- |
| lane (vàng đôi) | **Vẽ thêm** f0–4 (hết ở f5), style double_solid, color yellow | Model nhận nhầm thành road_text; không có lane nào trong pre-label |
| traffic_light (đèn treo có số đếm ngược) | Cắt còn f0–7 | Đèn đi ra khỏi mép trên; từ f11 bị gán nhầm sang đèn cột bên phải (ID switch) |
| traffic_light ×3 | Xoá | 1 là biển cấm đỗ (vòng đỏ nền xanh) bị nhận nhầm thành đèn; 2 là đốm tối nhỏ không có đèn sáng |
| traffic_sign ×1 | Xoá | Trùng với cụm biển ở cột giữa |
| crosswalk ×1 | Xoá | Mảnh của vạch qua đường chính bị xe máy che (f1–3) |

Ghi chú chung v05, v06: toạ độ box đèn/biển đã làm mượt theo thời gian (trung vị 3 frame) để giảm giật hình (QCV-23); không tính vào cột "Sửa".

## v11 (riêng, cao tốc, đêm)

| Track | Sửa gì | Lý do |
| --- | --- | --- |
| lane ×10 → 4 | Gom các đoạn vạch nét đứt thẳng hàng thành 1 vạch, nối track | Mỗi đoạn vạch bị tách thành 1 track (ID switch) |
| lane (2 vạch hai bên làn xe đang chạy) | style → dashed | Thấy rõ khoảng hở giữa các đoạn ở f8, f13 |
| lane (2 vạch ngoài cùng) | style → unknown | Nằm trong vùng tối, không phân biệt được liền/đứt |
| traffic_light | Xoá | Là đèn hậu xe; clip không có đèn giao thông |
| traffic_sign (biển chỉ dẫn xanh) | group unknown → informatory; bỏ keyframe f13 bị cắt cụt | Màu nền xanh; box f13 chỉ phủ một phần biển |
| traffic_sign (biển hình thoi cam) | **Vẽ thêm** f14–19, group warning | Không model nào bắt được (bỏ sót) |

## v12 (riêng, hẻm chợ, ngày)

| Track | Sửa gì | Lý do |
| --- | --- | --- |
| drivable | Lấp vùng bị xe máy, người che; bật occluded ở 20 frame; dừng ở dải phản chiếu táp-lô | Guideline: vùng bị che vẫn giữ polygon và đánh dấu occluded |

## 3 chỗ model bỏ sót / sai nhiều nhất (cho prelabel_report và edge_cases)
1. v11 f14–19: biển cảnh báo hình thoi cam nhỏ ở chân trời ban đêm, cả 4 model đều không thấy.
2. v05 f0–6, f9–11: chữ "BUS ONLY" bị nhận là vạch làn.
3. v05: cột quảng cáo, hộp đèn trên nóc taxi, biển trạm xe đạp bị nhận là biển giao thông (6/12 biển là sai).

## Edge case đề xuất (ghi vào edge_cases.csv ở Task 5)
- v06: một box gom cả cụm nhiều biển trên cùng cột, nên tách thành từng biển hay giữ một box?
- v06: đèn không sáng hoặc quay hướng khác (chỉ thấy vỏ đèn) có gán không? (Đang giữ, color = unknown)
- v05 f0–14: đèn tín hiệu cho người đi bộ (hình bàn tay cam) có gán `traffic_light` không? Màu là gì? (Đang giữ, color = unknown)
- v11: kiểu vạch (`lane.style`) ban đêm khi đèn pha không chiếu tới, ghi unknown hay đoán theo luật đường cao tốc?
- v11 f3–6: chữ và mũi tên trên mặt đường (`road_text`, `road_arrow`) đang nằm ngoài guideline v0, có nên thêm vào v1 không?
