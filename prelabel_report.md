# Pre-label Report

## 1. Thông tin model

### 1a. YOLO11n (Colab) – Thức

- Model: YOLO11n
- Weight: `yolo11n.pt`
- Confidence threshold: `0.25`
- Thiết bị chạy: Google Colab GPU/CPU — bổ sung chính xác sau khi chạy
- Ngày chạy: 04/12/2026

### Class được mapping theo guideline

| Tên class của model | Tên class trong guideline/CVAT |
|---|---|
| `traffic light` | `traffic_light` |
| `stop sign` | `traffic_sign` |

YOLO COCO mặc định chưa được huấn luyện cho các lớp `lane`, `road_curb`, `crosswalk`, `drivable`, `stop_line`, `road_arrow` và `road_text`. Các lớp này cần model custom hoặc gán thủ công.

### 1b. Ghép 4 model (máy cá nhân, CPU) – Thắng, dùng cho v05, v06, v11, v12

| Model | Dữ liệu huấn luyện | Dùng cho lớp |
|---|---|---|
| Mask2Former Swin-L | Mapillary Vistas (semantic) | `drivable`, `lane`, `crosswalk`, `traffic_light`, `traffic_sign` |
| SegFormer-B2 | Cityscapes | `drivable`, `traffic_light`, `traffic_sign` (bản đồ xác suất) |
| YOLOP (ONNX) | BDD100K | `drivable`, `lane` |
| YOLO11x + TTA | COCO | `traffic_light`, `traffic_sign` (stop sign) |

- Bỏ phiếu: `drivable` cần ≥ 2 model đồng ý; box cần ≥ 2 nguồn hoặc YOLO conf ≥ 0,5; box chỉ 1 nguồn phải giữ được ≥ 4 frame liên tiếp.
- Clip đêm (v11, v13, v14) chạy thêm bản ảnh tăng sáng CLAHE rồi lấy trung bình.
- Tracking: ghép theo IoU / khoảng cách tâm, gộp các đoạn vạch thẳng hàng, làm mượt box (trung vị 3 frame). Xuất CVAT for video 1.1 có track ID.
- Sau khi chạy model: sửa tay qua file chỉnh sửa, chỉ giữ 5 lớp của guideline v0.

## 2. Kết quả kiểm tra pre-label

Ba nguồn pre-label, mỗi người đếm so với đúng file mình đã import:

| Ký hiệu | File | Định dạng | Nội dung |
|---|---|---|---|
| **A** | `labels/v05_prelabel_tracks.xml`, `labels/v06_prelabel_tracks.xml` | track (CVAT for video) | Pre-label chung cho 2 clip overlap: v05 5 track, v06 9 track |
| **B** | `labels/vXX_prelabel.xml` (YOLO11n, Thức) | ảnh, không có ID | Chỉ box `traffic_light`: v08 53, v09 39, v13 14 nhãn-frame; v07, v10, v14 trống |
| **C** | Ghép 4 model (mục 1b, Thắng) | track | Đủ 5 lớp |

Cách đếm (script so bản pre-label với file nộp Round 1, cùng lớp, cùng frame):

- `accept` (giữ): khớp IoU ≥ 0,9, cùng khoảng frame (±1) và cùng thuộc tính có sẵn trong pre-label.
- `edit` (sửa): cùng vật (IoU ≥ 0,5; vạch: dải 20 px, IoU ≥ 0,3) nhưng sửa hình, khoảng frame hoặc thuộc tính, kể cả nối track bị tách.
- `delete` (xoá): không khớp vật nào trong bản nộp, hoặc bị gộp vào track khác.
- `missed` (bỏ sót): có trong bản nộp nhưng pre-label không có.
- Nguồn **B** không có ID nên đếm theo **nhãn-frame** (mỗi box ở mỗi frame tính 1). Nguồn **A**, **C** đếm theo **track**. File nộp dạng ảnh (Thức) được nối thành track bằng IoU và khoảng cách tâm trước khi đếm.

> Số liệu tự động, lead chốt lại trước khi nộp. Dòng của Thắng (nguồn C) đếm tay theo nhật ký sửa trong `Data/Label/Round1/thang/round1_edits_thang.md`.

| Clip | Người kiểm | Nguồn | Đơn vị | Pre-label | Accept | Edit | Delete | Missed | Bản nộp | Ghi chú |
|---|---|---|---|---:|---:|---:|---:|---:|---:|---|
| `v05` | Thắng | C | track | 27 | 9 | 5 | 13 | 0 | 14 | 6/12 biển là sai (kiosk, hộp đèn taxi, biển trạm xe đạp); chữ BUS ONLY bị nhận là vạch |
| `v05` | Hoàng Anh | A | track | 5 | 1 | 4 | 0 | 0 | 5 | |
| `v05` | Thức | A | track | 5 | 0 | 4 | 1 | 3 | 7 | File nộp dạng ảnh |
| `v05` | Nam | A | track | 5 | 0 | 5 | 0 | 4 | 9 | Thêm đèn nhỏ ở xa |
| `v06` | Thắng | C | track | 18 | 12 | 1 | 5 | 1 | 14 | Biển cấm đỗ bị nhận là đèn; vạch vàng đôi bị nhận là `road_text` |
| `v06` | Hoàng Anh | A | track | 9 | 4 | 5 | 0 | 2 | 11 | |
| `v06` | Thức | A | track | 9 | 0 | 7 | 2 | 14 | 21 | File nộp dạng ảnh; gán từng bóng đèn, từng biển |
| `v06` | Nam | A | track | 9 | 0 | 3 | 6 | 7 | 10 | Không gán biển |
| `v07` | Thức | B | nhãn-frame | 0 | 0 | 0 | 0 | 80 | 80 | YOLO không ra box nào; gán tay toàn bộ |
| `v08` | Thức | B | nhãn-frame | 53 | 3 | 44 | 6 | 208 | 255 | Phần lớn box đèn được chỉnh lại khung |
| `v09` | Nam | B | nhãn-frame | 39 | 8 | 29 | 2 | 232 | 269 | |
| `v10` | Nam | B | nhãn-frame | 0 | 0 | 0 | 0 | 164 | 164 | YOLO không ra box nào |
| `v11` | Thắng | C | track | 13 | 1 | 5 | 7 | 1 | 7 | Đêm: mỗi đoạn vạch đứt tách 1 track; đèn hậu xe bị nhận là đèn |
| `v12` | Thắng | C | track | 1 | 0 | 1 | 0 | 0 | 1 | `drivable` khoét quanh xe máy; lấp lại, bật `occluded` |
| `v13` | Hoàng Anh | B | nhãn-frame | 14 | 0 | 0 | 14 | 92 | 92 | Cả 14 box đèn YOLO bị xoá (đêm mưa); HA xác nhận lý do |
| `v14` | Hoàng Anh | B | nhãn-frame | 0 | 0 | 0 | 0 | 111 | 111 | YOLO không ra box nào |

**Tổng hợp theo nguồn:**

| Nguồn | Đơn vị | Pre-label | Accept | Edit | Delete | Missed |
|---|---|---:|---:|---:|---:|---:|
| A (chung, 2 clip × 3 người) | track | 42 | 5 (12 %) | 28 (67 %) | 9 (21 %) | 30 |
| B (YOLO11n, 6 clip) | nhãn-frame | 106 | 11 (10 %) | 73 (69 %) | 22 (21 %) | 887 |
| C (ghép 4 model, 4 clip) | track | 59 | 22 (37 %) | 12 (20 %) | 25 (42 %) | 2 |

Nhận xét: YOLO11n (COCO) chỉ phủ đèn nên gần như mọi nhãn ở nguồn B phải gán tay (887 nhãn-frame bỏ sót). Bản ghép 4 model phủ đủ 5 lớp, bỏ sót rất ít (2 track) nhưng có nhiều nhãn thừa (42 % bị xoá), chủ yếu là biển và đèn nhận nhầm.

## 3. ID switch trước khi sửa

Cách kiểm: đếm số chỗ một vật bị tách thành nhiều track trong pre-label (hoặc hai vật dùng chung một track), so với bản nộp. Nguồn C kiểm thêm bằng `tools/prelabel/review.py` (nhảy ngang > 15 % chiều rộng ảnh, bbox đổi > 2 lần) và xem ảnh vẽ track.

| Clip | Nguồn | Số ID switch | Ghi chú |
|---|---|---:|---|
| `v05` | A | 0 | So với bản nộp của Hoàng Anh, Nam |
| `v05` | C | 4 | Vạch trái tách ID khi taxi che f4–7; vạch phải nhảy sang vật khác ở f19 (464 px); đèn lớn và biển trắng tách ID khi ra mép trên |
| `v06` | A | 0 | So với bản nộp của Hoàng Anh, Nam |
| `v06` | C | 1 | Đèn treo đếm ngược: từ f11 track bị gán sang đèn cột bên phải |
| `v11` | C | 6 | 10 đoạn vạch đứt thuộc 4 vạch |
| `v12` | C | 0 | |
| `v07`–`v10`, `v13`, `v14` | B | – | Pre-label dạng ảnh, không có ID nên không đếm được |

## 4. Ba trường hợp model bỏ sót / sai nhiều nhất

### Case 1
- Clip/frame: `v11` f14–f19
- Class: `traffic_sign`
- Mô tả: biển cảnh báo hình thoi màu cam rất nhỏ ở chân trời ban đêm; cả 4 model đều không bắt được.
- Cách xử lý: vẽ tay bằng ngưỡng màu HSV cam, `group = warning`. Edge case E11.

### Case 2
- Clip/frame: `v05` f0–f6, f9–f11
- Class: `lane`
- Mô tả: chữ "BUS ONLY" trên mặt đường bị Mask2Former và YOLOP nhận là 2 vạch làn.
- Cách xử lý: xoá 2 track. Edge case E12.

### Case 3
- Clip/frame: `v05` f0–f19
- Class: `traffic_sign`
- Mô tả: cột quảng cáo trạm xe buýt, hộp đèn trên nóc taxi, 2 biển trạm xe đạp và một đám người đi bộ bị nhận là biển giao thông (6/12 biển là sai).
- Cách xử lý: xoá 6 track; đề xuất CR-07 (không gán bảng quảng cáo, biển hiệu).

## 5. Quyết định sử dụng pre-label

Pre-label được sử dụng làm bản nháp để annotator kiểm tra và sửa. Các nhãn không được giữ nguyên máy móc; mọi trường hợp `edit`, `delete` và `missed` phải được ghi nhận.

Hai clip overlap vẫn phải được gán độc lập bởi các annotator, không dùng pre-label để làm mất tính độc lập của phép đo đồng thuận.
