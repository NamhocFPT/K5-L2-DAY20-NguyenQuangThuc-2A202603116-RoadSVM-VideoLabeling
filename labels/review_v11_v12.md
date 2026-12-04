# Review pre-label v11, v12

**File:** `labels/v11_prelabel.xml`, `labels/v12_prelabel.xml` (CVAT for video 1.1, có track ID)
**Tạo bởi:** `tools/prelabel/run.py` (Mask2Former-Mapillary + SegFormer-Cityscapes + YOLOP + YOLO11x, bỏ phiếu) và chỉnh tay trong `tools/prelabel/corrections/`
**Kiểm tự động:** `python tools/prelabel/review.py labels/v11_prelabel.xml labels/v12_prelabel.xml`: **0 lỗi** ở cả hai clip.

## v11 (cao tốc, đêm): 12 track, 136 shape

| Track | Lớp | Frame | Thuộc tính | Kết luận review |
| --- | --- | --- | --- | --- |
| 0 | drivable | 0–19 | – | Đúng |
| 1, 4 | lane | 0–19 | dashed, white | 2 vạch hai bên làn xe đang chạy; thấy rõ khoảng hở giữa các đoạn ở f8, f13 |
| 2, 3 | lane | 0–19 | **unknown**, white | Vạch ngoài cùng nằm trong vùng tối, không phân biệt được liền/đứt nên để `unknown` |
| 5, 6 | road_curb | 0–18, 0–5 | – | Mép đường phải/trái. **Guideline v0 chưa cho gán lớp này** |
| 7 | road_arrow | 6–7 | straight | Mũi tên đi thẳng. **Thiếu f3–f5** (mũi tên còn nhỏ, model chưa tách được): annotator vẽ thêm |
| 8, 9 | road_text | 3–6, 4–6 | text trống | Chữ Hàn trong làn xe đang chạy và làn trái, toạ độ đo tay. Box phình nhanh là do phối cảnh, đúng. **Guideline v0 chưa cho gán lớp này** |
| 10 | traffic_sign | 0–19 | informatory | Biển chỉ dẫn xanh |
| 11 | traffic_sign | 14–19 | warning | Biển cảnh báo hình thoi cam. Thêm tay vì không model nào bắt được |

Đã sửa so với bản tự động:
- Xoá `traffic_light`: thực chất là đèn hậu xe, clip này không có đèn giao thông.
- Xoá `road_text` tự động: các box lẫn vạch làn và vạch chéo.
- Vạch nét đứt trước bị tách thành 10 track ngắn (đổi ID); nay gộp còn 4 track xuyên suốt clip.

## v12 (hẻm chợ, ngày): 1 track, 20 shape

| Track | Lớp | Frame | Kết luận review |
| --- | --- | --- | --- |
| 0 | drivable | 0–19 | Đúng. Vùng bị xe máy/người che đã được lấp và bật `occluded` ở cả 20 frame. Dừng tại dải phản chiếu táp-lô (vùng không gán) |

- Không có `lane`, `crosswalk`, `traffic_light` hay `traffic_sign` nhìn thấy được trong clip.
- Xoá `road_curb`: hẻm sát mặt tiền, không có bó vỉa; model nhầm mép sạp hàng.

## Annotator cần làm trong CVAT
1. v11: vẽ thêm `road_arrow` cho f3–f5. Kiểm biên trái của `drivable` ở các frame có vệt đèn xe ngược chiều (f6, f15–f17).
2. v12: tỉa `drivable` ở chỗ polygon lấn lên sạp hàng hoặc chân người đứng bên lề (ví dụ bên phải f13).
3. Chốt với Guideline owner: giữ hay xoá `road_curb`, `road_text`, `road_arrow` (v0 chỉ cho 5 lớp; muốn giữ thì cần form đề xuất).
