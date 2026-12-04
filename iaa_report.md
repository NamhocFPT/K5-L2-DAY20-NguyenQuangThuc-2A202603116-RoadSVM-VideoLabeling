# Báo cáo đồng thuận (IAA) – nhóm 2A202603116

**Người lập:** Nguyễn Quốc Thắng (Reviewer Round 1)
**Công cụ:** `iaa_video` (F1 Hungarian IoU ≥ 0,5; polyline: dải 20 px, IoU ≥ 0,3), CVAT for video 1.1
**Clip overlap:** v05 (vạch rõ, ngày, New York) · v06 (giao lộ có đèn, ngày, TP.HCM, nhiều xe máy)

> **Trạng thái:** v0 đo trên **3/4 người** (Đỗ Hoàng Anh, Nguyễn Quốc Thắng, Nguyễn Quang Thức). Nguyễn Hoài Nam chưa nộp; chạy lại script khi có file. Phần v1 điền sau Round 2.

## 1. Đồng thuận v0 (Round 1)

Số liệu là **trung bình 3 cặp người** (HA–Thắng, HA–Thức, Thắng–Thức), đủ 20 frame mỗi clip.

| Chỉ số | v05 | v06 | Ngưỡng | Đánh giá |
| --- | --- | --- | --- | --- |
| F1 micro (mọi lớp) | **0,58** (0,38 / 0,94 / 0,41) | **0,38** (0,30 / 0,52 / 0,33) | gần 1 | Thấp |
| F1 `drivable` | 0,85 | 1,00 | | Tốt |
| F1 `crosswalk` | 1,00 | 0,97 | | Tốt |
| F1 `lane` | 0,79 | **0,04** | | v06 rất thấp |
| F1 `traffic_light` | **0,35** | **0,23** | | Thấp |
| F1 `traffic_sign` | **0,00** | **0,32** | | Thấp nhất |
| Độ lệch đường vạch | 6,3 px (6,0 / 8,2 / 4,7) | 35,2 px (1 cặp) | ≤ 5 px | Chưa đạt |
| kappa `lane.style` | 1,00 / 0,00 / 0,00 (khớp thô 100 / 44 / 54 %) | – (n = 2) | ≥ 0,8 | Chưa đạt |
| kappa `lane.color` | 1,00 | 0,00 (n = 2) | ≥ 0,8 | v05 tốt |
| kappa `traffic_light.color` | 0,00 (n ≤ 3) | 1,00 / 0,00 / 0,00 (khớp thô 100 / 73 / 72 %) | ≥ 0,8 | Chưa đạt |
| kappa `traffic_sign.group` | – (chỉ 1 người gán biển) | 0,00 / 0,00 / 1,00 (khớp thô 0 / 0 / 100 %) | ≥ 0,8 | Chưa đạt |
| ID switch (HA–Thắng) | 0 | 0 | thấp | Tốt |
| ID switch (cặp có Thức) | không đo được | không đo được | | File của Thức xuất dạng ảnh (`<image>`), không có ID track |
| Flicker (HA / Thắng / Thức) | 0 / 3 / 0 | 0 / 0 / 0 | 0 | Thắng: 3 lần đổi màu đèn ở v05 |

**Cách đọc:**
- Vùng (`drivable`, `crosswalk`) đồng thuận cao. Bất đồng tập trung ở **đèn, biển và vạch**: lớp có quy tắc v0 chỉ một câu ("biển nhìn thấy rõ", "gán cụm đèn hoặc từng đèn").
- Cặp HA–Thức ở v05 đạt 0,94 vì cả hai chỉ gán đèn lớn gần camera và không gán biển. Thắng gán thêm đèn, biển nhỏ ở xa (box 10–20 px), nên F1 của 2 cặp còn lại tụt xuống ~0,4.
- kappa = 0 dù khớp thô 72 % là do một người chỉ dùng một giá trị (Thức để `color = unknown` cho mọi đèn). kappa trừ phần trùng do ngẫu nhiên nên về 0. Đây là bất đồng thật về quy tắc ghi màu, không phải lỗi tính.

## 2. Ba chỗ đồng thuận thấp nhất (đưa vào Task 5)

| # | Clip / frame | Lớp | F1 / kappa | Ba người gán thế nào | Loại |
| --- | --- | --- | --- | --- | --- |
| 1 | v05 f0–19 | `traffic_sign`, `traffic_light` | F1 sign 0,00; light 0,35 | HA, Thức: chỉ 1 đèn lớn góc trên trái (f0–2), 0 biển. Thắng: 3–4 đèn + 3–5 biển nhỏ ở xa (rộng 10–40 px) mỗi frame | **B**: v0 không có ngưỡng kích thước tối thiểu |
| 2 | v06 f0–19 | `traffic_light`, `traffic_sign` | F1 light 0,23; sign 0,32 | Đèn: HA, Thắng vẽ **1 box cho cả hộp đèn** (2–3 đèn/frame); Thức vẽ **từng bóng / mảnh** (6–9 đèn/frame). Biển: HA, Thức vẽ **từng biển**; Thắng vẽ **1 box cho cả cụm biển** trên cùng cột | **B**: v0 ghi "gán cụm đèn hoặc từng đèn", đọc ra hai cách |
| 3 | v06 f0–19 | `lane` | F1 0,04; lệch 35 px | HA, Thắng: vạch vàng đôi f0–4, `double_solid`/`yellow`, mỗi người vẽ một đường khác (mép trong / tâm). Thức: 2 vạch `solid`/`white` suốt 20 frame | **B** (vẽ vạch đôi bằng 1 hay 2 polyline, ở đâu) + **A** (màu, kiểu sai) |

Bất đồng phụ:
- `lane.style` vạch trái v05 (dashed / solid).
- `traffic_sign.group` v06 (HA ghi `prohibitory`, Thắng, Thức ghi `unknown` cho cùng biển).

Hai bất đồng phụ này được ghi trong `edge_cases.csv`.

## 3. Hạn chế của phép đo
- Thiếu file của Nam. Với 4 người sẽ có 6 cặp, cần chạy lại.
- Thức xuất file dạng ảnh, nên ID switch chỉ đo được cho cặp HA–Thắng. Đề nghị Round 2 xuất **CVAT for video 1.1** (`<track>`).
- Nhãn của Thắng bắt đầu từ pre-label 4 model rồi sửa bằng script, nên có thiên hướng gán nhiều vật nhỏ mà model bắt được.

## 4. Đồng thuận v1 (Round 2) – chưa đo

| Chỉ số | v05 v0 → v1 | v06 v0 → v1 |
| --- | --- | --- |
| F1 micro | 0,58 → … | 0,38 → … |
| kappa (trung bình các thuộc tính) | … → … | … → … |
| ID switch | 0 → … | 0 → … |
| Flicker | 3 → … | 0 → … |

Lệnh đo lại:
```
python tools/iaa/iaa_video.py Data/Label/Round2/*/*_v05_*.xml --out=iaa_v05_v1.md
python tools/iaa/iaa_video.py Data/Label/Round2/*/*_v06_*.xml --out=iaa_v06_v1.md
```

## Phụ lục – bảng F1 theo từng cặp (v0)

Thứ tự cặp: HA–Thắng / HA–Thức / Thắng–Thức.

| Lớp | v05 | v06 |
| --- | --- | --- |
| crosswalk | 1,00 / 1,00 / 1,00 | 0,95 / 1,00 / 0,95 |
| drivable | 0,70 / 1,00 / 0,85 | 1,00 / 1,00 / 1,00 |
| lane | 0,72 / 0,90 / 0,76 | 0,00 / 0,12 / 0,00 |
| traffic_light | 0,03 / 1,00 / 0,03 | 0,18 / 0,27 / 0,26 |
| traffic_sign | 0,00 / – / 0,00 | 0,10 / 0,63 / 0,22 |
| **micro** | 0,38 / 0,94 / 0,41 | 0,30 / 0,52 / 0,33 |
