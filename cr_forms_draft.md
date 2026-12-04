# Bản nháp form đề xuất sửa guideline – nhóm 2A202603116 (số liệu IAA 4 người)

Người soạn: Nguyễn Quốc Thắng (Reviewer), dựa trên `iaa_report.md` và `edge_cases.csv`.
**Guideline owner (Thức) gửi qua Google Form của lớp.** Ảnh bằng chứng phải làm mờ biển số và mặt người trước khi gửi (QCD-26). Sau khi gửi, ghi mã `cr_id` thật và kết quả duyệt vào cột `form_id` của `edge_cases.csv`.

---

## CR-2A202603116-01 · Ngưỡng kích thước tối thiểu cho đèn và biển
- **team / proposer:** 2A202603116 / Nguyễn Quốc Thắng
- **evidence:** v05 f0–f19 (đèn, biển nhỏ ở cuối đại lộ, box rộng 10–40 px); v06 f0–f19 (biển tròn viền đỏ ≈ 15 px trên cột giữa giao lộ). Edge case E01, E06.
- **current_rule:** "Gán biển báo nhìn thấy rõ bằng bounding box." Không có quy định kích thước cho đèn.
- **problem:** "Nhìn thấy rõ" được đọc ra nhiều cách. HA và Thức không gán vật nhỏ ở xa. Nam gán đèn xa (rộng 6–7 px) nhưng không gán biển. Thắng gán mọi đèn, biển thấy được. Kết quả ở v05 (trung bình 6 cặp): F1 `traffic_sign` = 0,00, `traffic_light` = 0,27. Với biển nhỏ thì nhóm biển cũng bất đồng (kappa `group` v06 = 0,33).
- **proposed_rule:** Chỉ gán `traffic_light` / `traffic_sign` khi **cạnh ngắn của box ≥ 12 px** ở ảnh 1280 px. Khi cạnh ngắn < 20 px thì `group` / `color` ghi `unknown` trừ khi thấy rõ màu sáng của đèn. Vật dưới ngưỡng không gán, và không bị tính là bỏ sót.
- **impact:** `traffic_light`, `traffic_sign` ở v05 và v06. Ước lượng: Thắng xoá 5–7 track ở v05 và 1–2 track ở v06; Nam xoá 2 track đèn xa ở v05; HA và Thức không đổi. Các clip riêng: kiểm lại v08, v10, v13.

## CR-2A202603116-02 · Đèn và biển gắn chung một cột
- **team / proposer:** 2A202603116 / Nguyễn Quốc Thắng
- **evidence:** v06 f0–f19, cột đèn bên phải (x ≈ 1060–1150) và cột biển bên trái (x ≈ 185–210) / giữa (x ≈ 840–860). Edge case E02.
- **current_rule:** "Gán cụm đèn hoặc từng đèn theo cấu hình CVAT." Với biển, quy tắc không nói gì.
- **problem:** Đèn: HA, Thắng và Nam vẽ 1 box cho cả hộp đèn; Thức vẽ từng bóng (6–9 box/frame thay vì 2–3). Biển: HA và Thức vẽ từng biển; Thắng vẽ 1 box cho cả cụm; Nam không gán biển. Kết quả ở v06 (trung bình 6 cặp): F1 `traffic_light` = 0,32, `traffic_sign` = 0,16.
- **proposed_rule:**
  - `traffic_light`: **1 box cho cả hộp đèn** (vỏ chứa các bóng của một hướng). Đèn đếm ngược gắn liền là một phần của hộp. Hai hộp đèn tách rời trên cùng cần là 2 box.
  - `traffic_sign`: **1 box cho từng biển**, kể cả khi nhiều biển chồng nhau trên cùng cột. Biển phụ (bảng chữ dưới biển chính) gán box riêng, `group` = `unknown`.
- **impact:** v06: Thức gộp ~6 box đèn mỗi frame thành 3 hộp; Thắng tách 2 box cụm biển thành 5–6 biển; Nam bổ sung 5–8 biển. Clip riêng: kiểm lại v08, v14.

## CR-2A202603116-03 · Cách vẽ vạch đôi
- **team / proposer:** 2A202603116 / Nguyễn Quốc Thắng
- **evidence:** v06 f0–f4, vạch vàng đôi ở góc dưới trái (x ≈ 345–460, y ≈ 617–720). Edge case E03.
- **current_rule:** v0 chỉ liệt kê `style = double_solid`, không nói vẽ 1 hay 2 polyline, đặt ở đâu.
- **problem:** HA và Nam vẽ 1 polyline ở mép trong (lệch nhau 5,5 px); Thắng vẽ ở tâm; Thức vẽ 2 vạch `solid`/`white` kéo dài cả 20 frame. Kết quả (trung bình 6 cặp): F1 `lane` = 0,18; độ lệch vạch 16 px (ngưỡng 5 px).
- **proposed_rule:** Vạch đôi (hai vạch song song cách nhau < 30 cm ngoài thực tế) vẽ **1 polyline ở tâm giữa hai vạch**, `style = double_solid` hoặc `solid_dashed`, `color` theo màu sơn. Track kết thúc ở frame cuối cùng còn thấy vạch.
- **impact:** `lane` ở v06: HA dời polyline (1 track); Thức thay 2 track bằng 1 track f0–4. Kiểm lại v14 nếu có vạch đôi.

## CR-2A202603116-04 · Khi nào ghi màu đèn `unknown` (dự phòng, gửi nếu còn thời gian)
- **team / proposer:** 2A202603116 / Nguyễn Quốc Thắng
- **evidence:** v06 f0–f19, đèn treo đếm ngược (box ≈ [1028,105,1150,147]) sáng xanh; v08 f14 ba đèn sáng xanh. Edge case E04.
- **current_rule:** "Màu đèn dùng red, yellow, green hoặc unknown."
- **problem:** Thức ghi `unknown` cho mọi đèn, kể cả đèn đang sáng rõ; Nam ghi `unknown` cho đèn treo ở f0 rồi `green` từ f4 (flicker). kappa `traffic_light.color` v06 = 0,26 dù khớp thô 71–100 %.
- **proposed_rule:** `unknown` **chỉ** dùng khi không thấy bóng nào sáng (đèn quay hướng khác, tắt, bị chói). Thấy bóng sáng thì ghi đúng màu của bóng đó. Đèn mũi tên ghi màu của mũi tên.
- **impact:** `traffic_light.color` ở v06 (Thức, ~25 nhãn-frame) và v08 (~102 nhãn-frame cần ghi lại màu).

## CR-2A202603116-05 · Phạm vi `drivable` ở giao lộ (ưu tiên gửi: ảnh hưởng lớn nhất)
- **team / proposer:** 2A202603116 / Nguyễn Quốc Thắng
- **evidence:** v06 f0–f19, giao lộ TP.HCM: phần đường ngược chiều bên trái vạch vàng đôi và nhánh đường cắt ngang phía trước. Edge case E17.
- **current_rule:** "Gán vùng mặt đường mà phương tiện có thể di chuyển."
- **problem:** "Có thể di chuyển" được hiểu theo hai cách. HA và Thắng hiểu là xe chạy được về mặt vật lý, nên vẽ toàn bộ mặt đường (polygon ~270–310 nghìn px²). Thức và Nam hiểu là được phép đi theo chiều xe, nên chỉ vẽ từ vạch vàng đôi sang phải (~85–165 nghìn px²). F1 `drivable` giữa Nam và HA/Thắng chỉ 0,25; trung bình v06 = 0,73 (v05 không có làn ngược chiều nên đạt 0,92).
- **proposed_rule:** `drivable` = **toàn bộ mặt đường mà xe chạy được về mặt vật lý** trong khung hình: gồm làn ngược chiều, nhánh giao lộ, vạch qua đường và vùng bị xe che (bật `occluded`). Không gồm vỉa hè, dải phân cách cứng, đảo giao thông có bó vỉa. Chiều được phép đi không tính vào lớp này; nếu cần, đề xuất lớp riêng `ego_lane` ở guideline sau.
- **impact:** `drivable` ở v06: Thức và Nam mở rộng polygon ở 20 frame (2 track). Clip riêng cần kiểm lại: v07, v08 (Thức), v09 (Nam), v14 (giao lộ).


## CR-2A202603116-06 · Kiểu vạch đổi dọc theo đường (vạch đứt chuyển thành vạch liền)
- **team / proposer:** 2A202603116 / Nguyễn Hoài Nam
- **evidence:** v10 f0–f19, vạch trái của làn ra cao tốc I-295: f0–f4 là vạch đứt, từ f5 đến mũi tách nhánh chuyển thành vạch liền. Edge case E15.
- **current_rule:** "`lane` có thuộc tính `style` (solid / dashed / double_solid / solid_dashed / unknown), bất biến trong track." Guideline không nói phải làm gì khi một vạch sơn đổi kiểu dọc theo đường.
- **problem:** Có hai cách làm, cách nào cũng không đúng hẳn với v0. Cách 1: giữ 1 track, chọn một `style` cho cả track (dashed hoặc solid), nên sai kiểu ở một đoạn frame. Cách 2: tách 2 track tại điểm đổi (v10 Round 1 làm theo cách này: track dashed f0–4, track solid f5–19), nên phát sinh ID switch khi đo IAA. Hai người làm khác nhau sẽ bị trừ F1 và kappa `lane.style` dù đều nhìn đúng vạch.
- **proposed_rule:** Khi kiểu vạch đổi ở **phần vạch gần camera nhất** (mép dưới khung hình), **kết thúc track cũ ở frame cuối còn kiểu cũ và mở track mới** từ frame đầu có kiểu mới. Không đổi `style` giữa chừng trong một track và không chọn một kiểu cho cả hai đoạn. Phép đo IAA không tính ID switch tại điểm tách này nếu frame tách của hai người lệch nhau ≤ 1 frame.
- **impact:** `lane` ở v10 (1 vạch đã tách thành 2 track, không cần sửa). Cần kiểm lại vạch ở lối ra/vào và mũi tách nhánh của v05, v09, v11. Ước lượng thay đổi ≤ 3 track.

## CR-2A202603116-07 · Biển tên đường và bảng quảng cáo không gán `traffic_sign`
- **team / proposer:** 2A202603116 / Nguyễn Hoài Nam
- **evidence:** v08 f0–f19, biển tên đường TATNALL (chữ trắng nền xanh lá) treo trên cần đèn, Thức gán `traffic_sign` / `unknown`. v09 f0–f19, bảng quảng cáo "AVAILABLE" bên đường bị pre-label nhận là biển, đã xoá ở Round 1. Edge case E08.
- **current_rule:** "Gán biển báo nhìn thấy rõ bằng bounding box, kèm `group` (prohibitory / warning / mandatory / informatory / auxiliary / unknown)." Guideline không định nghĩa thế nào là biển báo.
- **problem:** Biển tên đường, biển hiệu cửa hàng và bảng quảng cáo có hình chữ nhật nền màu, giống biển chỉ dẫn. Có người gán (`informatory` hoặc `unknown`), có người bỏ qua, nên `traffic_sign` bị tính bỏ sót hoặc thừa và `group` bất đồng. Model pre-label cũng nhận nhầm bảng quảng cáo là biển.
- **proposed_rule:** Chỉ gán `traffic_sign` cho **biển điều khiển giao thông**, gồm biển cấm, biển nguy hiểm/cảnh báo, biển hiệu lệnh, biển chỉ dẫn hướng đi/làn/lối ra, và biển phụ gắn dưới các biển này. **Không gán** biển tên đường, biển số nhà, biển hiệu cửa hàng, bảng quảng cáo, bảng điện tử thông tin. Trường hợp không chắc thì không gán và ghi vào edge-case log. (Guideline owner đối chiếu danh mục nhóm biển với QCVN 41 trước khi gửi.)
- **impact:** `traffic_sign` ở v08: Thức xoá 1 track (TATNALL). Cần kiểm lại các clip có biển treo trên cần đèn hoặc biển hiệu ven đường: v06, v09, v13, v14. Ước lượng thay đổi 1–4 track.
