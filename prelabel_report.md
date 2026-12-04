# Pre-label Report

## 1. Thông tin model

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

## 2. Kết quả kiểm tra pre-label

Đếm từng nhãn trước khi sửa:

- `accept`: nhãn đúng, giữ nguyên.
- `edit`: đúng vật nhưng phải sửa box hoặc thuộc tính.
- `delete`: model nhận nhầm hoặc nhãn không cần.
- `missed`: model bỏ sót vật thuộc class cần gán.

| Clip | Class | Accept | Edit | Delete | Missed | Ghi chú |
|---|---|---:|---:|---:|---:|---|
| `v05` | `traffic_light` |  |  |  |  |  |
| `v05` | `traffic_sign` |  |  |  |  |  |
| `v06` | `traffic_light` |  |  |  |  |  |
| `v06` | `traffic_sign` |  |  |  |  |  |
| `v07` | `traffic_light` |  |  |  |  |  |
| `v07` | `traffic_sign` |  |  |  |  |  |

## 3. ID switch trước khi sửa

| Clip | Số ID switch | Cách kiểm tra | Ghi chú |
|---|---:|---|---|
| `v05` |  |  |  |
| `v06` |  |  |  |
| `v07` |  |  |  |

## 4. Ít nhất 3 trường hợp model bỏ sót

### Case 1

- Clip/frame: `...`
- Class: `...`
- Mô tả: `...`
- Cách xử lý: `...`

### Case 2

- Clip/frame: `...`
- Class: `...`
- Mô tả: `...`
- Cách xử lý: `...`

### Case 3

- Clip/frame: `...`
- Class: `...`
- Mô tả: `...`
- Cách xử lý: `...`

## 5. Quyết định sử dụng pre-label

Pre-label được sử dụng làm bản nháp để annotator kiểm tra và sửa. Các nhãn không được giữ nguyên máy móc; mọi trường hợp `edit`, `delete` và `missed` phải được ghi nhận.

Hai clip overlap vẫn phải được gán độc lập bởi các annotator, không dùng pre-label để làm mất tính độc lập của phép đo đồng thuận.
