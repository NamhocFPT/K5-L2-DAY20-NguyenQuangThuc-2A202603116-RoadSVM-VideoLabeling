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

Đếm theo track (5 lớp của v0), so bản model với bản nộp Round 1:

- `accept`: giữ nguyên.
- `edit`: đúng vật nhưng sửa hình, keyframe, thuộc tính hoặc nối track bị tách.
- `delete`: model nhận nhầm, nhãn thừa, hoặc track bị gộp vào track khác.
- `missed`: model bỏ sót, phải vẽ thêm.

| Clip | Người kiểm | Track model | Accept | Edit | Delete | Missed | Track nộp | Ghi chú |
|---|---|---:|---:|---:|---:|---:|---:|---|
| `v05` | Thắng | 27 | 9 | 5 | 13 | 0 | 14 | 6/12 biển là sai (kiosk, hộp đèn taxi, biển trạm xe đạp); chữ BUS ONLY bị nhận là vạch |
| `v06` | Thắng | 18 | 12 | 1 | 5 | 1 | 14 | Biển cấm đỗ bị nhận là đèn; vạch vàng đôi bị nhận là `road_text` |
| `v11` | Thắng | 13 | 1 | 5 | 7 | 1 | 7 | Đêm: mỗi đoạn vạch đứt tách thành 1 track; đèn hậu xe bị nhận là đèn |
| `v12` | Thắng | 1 | 0 | 1 | 0 | 0 | 1 | `drivable` khoét quanh xe máy; lấp lại và bật `occluded` |
| **Tổng (4 clip)** | | **59** | **22 (37 %)** | **12 (20 %)** | **25 (42 %)** | **2** | **36** | |
| `v07` | Thức | | | | | | | |
| `v08` | Thức | | | | | | | |
| `v09` | Nam | | | | | | | |
| `v10` | Nam | | | | | | | |
| `v13` | Hoàng Anh | | | | | | | |
| `v14` | Hoàng Anh | | | | | | | |

## 3. ID switch trước khi sửa

Cách kiểm: `tools/prelabel/review.py` (nhảy ngang > 15 % chiều rộng ảnh, bbox đổi > 2 lần) + xem ảnh vẽ track; đếm số chỗ một vật bị tách thành nhiều ID hoặc hai vật dùng chung một ID.

| Clip | Số ID switch | Ghi chú |
|---|---:|---|
| `v05` | 4 | Vạch trái tách ID khi taxi che f4–7; vạch phải nhảy sang vật khác ở f19 (464 px); đèn lớn và biển trắng tách ID khi ra mép trên |
| `v06` | 1 | Đèn treo đếm ngược: từ f11 track bị gán sang đèn cột bên phải |
| `v11` | 6 | 10 đoạn vạch đứt thuộc 4 vạch |
| `v12` | 0 | |
| `v07`–`v10`, `v13`, `v14` | | Người gán điền |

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
