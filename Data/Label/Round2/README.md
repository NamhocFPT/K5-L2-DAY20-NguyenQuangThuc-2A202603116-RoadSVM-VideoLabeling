# Round 2 (guideline v1) – overlap clip v05, v06

| Thư mục | Cách làm |
| --- | --- |
| `thang/` | Thắng tự sửa theo v1: áp các luật tự động bên dưới, sau đó sửa tay drivable, đèn, biển |
| `hoanganh/`, `thuc/`, `nam/` | **Chưa phải bản người gán tự làm.** Lead lấy nhãn Round 1 của từng người và chỉ áp tự động các luật v1 đo được bằng số (xem bên dưới). Người gán cần tự sửa phần còn lại rồi ghi đè file |
| `gold/` | Team-gold: bỏ phiếu ≥ 2/4 người cho crosswalk, lane, traffic_light, traffic_sign; drivable theo CR-05/CR-08. Chi tiết ở `iaa_report.md` mục 5 |

**Luật được áp tự động:**
- CR-02: gộp các box bóng đèn chồng nhau thành 1 vỏ.
- CR-01: bỏ nhãn-frame đèn, biển có cạnh ngắn < 12 px; biển < 20 px ghi `group = unknown`.
- CR-08: nối track vạch bị ngắt ≤ 5 frame.
- File dạng ảnh được nối thành track CVAT for video 1.1.

**Rework (áp cho cả 4 người, chỉ dùng hình vẽ của chính người đó):**
- CR-08: bù phần `drivable` bị khoét quanh xe (bao lồi ∩ box xe từ YOLO11x); bật `occluded` khi xe che.
- Màu đèn: đọc bóng đang sáng (HSV) cho track đang `unknown` hoặc flicker; chỉ tự gán `red`, `green`.

Chi tiết cách sửa ở `Data/Label/Rework/README.md`.

**Chưa sửa (cần người gán phán đoán):**
- Phạm vi `drivable` theo CR-05.
- Tách cụm biển theo CR-02.
