# Cấu hình nhãn CVAT dùng chung

`labels_v0.json` là bộ nhãn chuẩn của nhóm, gồm **đủ 9 lớp phần tử đường** mà bài Lab Day 20 cho phép (theo Guideline Road v2.0). Mọi project/task CVAT của nhóm dùng đúng file này để tên lớp, kiểu vẽ và thuộc tính giống nhau giữa các annotator (cần cho đo đồng thuận ở Task 4, 6).

Khai báo đủ 9 lớp để khi guideline v1 thêm lớp (qua form được duyệt) thì không phải sửa project. **Lớp nào được gán là do guideline quyết định**, không phải do file này: lớp không có trong guideline hiện hành thì không vẽ.

| Lớp | Kiểu vẽ | Thuộc tính | Đổi theo frame |
| --- | --- | --- | --- |
| `lane` | polyline | `style`: solid / dashed / double_solid / solid_dashed / unknown · `color`: white / yellow / unknown | không |
| `road_curb` | polyline | – | – |
| `crosswalk` | polygon | – | – |
| `drivable` | polygon | – | – |
| `traffic_light` | rectangle | `color`: red / yellow / green / unknown | **có**: chỉ đổi tại frame đèn đổi thật |
| `traffic_sign` | rectangle | `group`: prohibitory (cấm) / warning (nguy hiểm) / mandatory (hiệu lệnh) / informatory (chỉ dẫn) / auxiliary (biển phụ) / unknown | không |
| `stop_line` | polyline | – | – |
| `road_arrow` | polygon | `direction`: straight / left / right / straight_left / straight_right / u_turn / unknown | không |
| `road_text` | rectangle | `text`: chữ đọc được trên mặt đường (bỏ trống nếu không đọc được) | không |

- `occluded` (bị che) và `outside` (ra khỏi hình) là cờ có sẵn của CVAT, không khai báo. Bị xe che: bật `occluded`, không xoá track.
- Tên thuộc tính khớp với các chỉ số trong lab: kappa đo trên `traffic_light.color`, `lane.style`, `lane.color`, `traffic_sign.group`; flicker đo trên các thuộc tính có thể đổi theo frame.
- Đặt mặc định `unknown` cho thuộc tính khó xác định để không ai phải đoán.

## Cách dùng

1. CVAT → **Projects → Create a new project**.
2. Phần **Labels** → tab **Raw** → xoá nội dung có sẵn → dán toàn bộ `labels_v0.json` → **Done** → **Submit**.
3. Tạo task trong project này để task kế thừa bộ nhãn. Mỗi clip một task, gồm 20 ảnh `raw/Frame/vXX/vXX_frame00.jpg … vXX_frame19.jpg`. Overlap clip (v05, v06): mỗi annotator một task riêng.
4. Khi gán: luôn vẽ ở chế độ **Track** để mỗi vật có một ID xuyên clip.

## Thay đổi

Chỉ sửa bộ nhãn khi có form đề xuất được duyệt (Task 5). Khi sửa, tạo file mới `labels_v1.json` và ghi mã form vào `changelog.md`; không sửa đè `labels_v0.json`.
