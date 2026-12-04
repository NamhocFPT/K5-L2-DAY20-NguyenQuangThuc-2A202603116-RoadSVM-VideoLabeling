# Nhãn pre-label

Notebook Colab sẽ tạo các file nhãn trong thư mục này theo mẫu:

```text
labels/
├── v01_prelabel.xml
├── v02_prelabel.xml
└── ...
```

Các file XML được xuất theo định dạng CVAT for video 1.1 để import thủ công vào task tương ứng.

## Pre-label dạng track cho overlap clip (v05, v06)

`v05_prelabel_tracks.xml` và `v06_prelabel_tracks.xml` là **pre-label chung** cho cả 4 annotator trên 2 overlap clip (nhóm đã thống nhất dùng). Nguồn: bản nháp do AI (Claude) tạo bằng cách ước lượng toạ độ trên frame, **không phải nhãn đúng**: mỗi người phải tự kiểm và sửa độc lập, không xem bài nhau.

- Định dạng **CVAT for video 1.1** (có track ID, keyframe), lớp và thuộc tính theo `cvat/labels_v0.json`.
- Import: task `v05_annN` / `v06_annN` → Actions → Upload annotations → **CVAT for video 1.1**.
- v05: 1 `traffic_light`, 1 `crosswalk`, 2 `lane`, 1 `drivable`. Chưa có `traffic_sign`.
- v06: 1 `traffic_light`, 5 `traffic_sign`, 1 `crosswalk`, 1 `lane` (vàng đôi), 1 `drivable`.
- Trong `prelabel_report.md` mỗi người đếm giữ / sửa / xoá / bỏ sót so với file này.

## Raw JSON

Thư mục `raw_json/` chứa bản JSON dễ đọc của cùng các nhãn:

```text
labels/raw_json/v05_prelabel.json
labels/raw_json/v06_prelabel.json
...
```

Schema `day20.raw-prelabel.v1` gồm `clip_id`, `frame_count`, danh sách `frames` và các `annotations`. Mỗi annotation có `label`, `shape: bbox`, tọa độ `x1/y1/x2/y2`, `occluded`, `source` và `confidence`.
