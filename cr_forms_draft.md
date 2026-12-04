# Bản nháp form đề xuất sửa guideline – nhóm 2A202603116

Người soạn: Nguyễn Quốc Thắng (Reviewer), dựa trên `iaa_report.md` và `edge_cases.csv`.
**Guideline owner (Thức) gửi qua Google Form của lớp.** Ảnh bằng chứng phải làm mờ biển số và mặt người trước khi gửi (QCD-26). Sau khi gửi, ghi mã `cr_id` thật và kết quả duyệt vào cột `form_id` của `edge_cases.csv`.

---

## CR-2A202603116-01 · Ngưỡng kích thước tối thiểu cho đèn và biển
- **team / proposer:** 2A202603116 / Nguyễn Quốc Thắng
- **evidence:** v05 f0–f19 (đèn, biển nhỏ ở cuối đại lộ, box rộng 10–40 px); v06 f0–f19 (biển tròn viền đỏ ≈ 15 px trên cột giữa giao lộ). Edge case E01, E06.
- **current_rule:** "Gán biển báo nhìn thấy rõ bằng bounding box." Không có quy định kích thước cho đèn.
- **problem:** "Nhìn thấy rõ" được đọc ra hai cách. HA và Thức không gán vật nhỏ ở xa. Thắng gán mọi đèn, biển thấy được. Kết quả ở v05: F1 `traffic_sign` = 0,00, `traffic_light` = 0,35. Với biển nhỏ thì nhóm biển cũng bất đồng (kappa `group` = 0,00).
- **proposed_rule:** Chỉ gán `traffic_light` / `traffic_sign` khi **cạnh ngắn của box ≥ 12 px** ở ảnh 1280 px. Khi cạnh ngắn < 20 px thì `group` / `color` ghi `unknown` trừ khi thấy rõ màu sáng của đèn. Vật dưới ngưỡng không gán, và không bị tính là bỏ sót.
- **impact:** `traffic_light`, `traffic_sign` ở v05 và v06. Ước lượng: Thắng xoá 5–7 track ở v05 và 1–2 track ở v06; HA và Thức không đổi. Các clip riêng: kiểm lại v08, v10, v13.

## CR-2A202603116-02 · Đèn và biển gắn chung một cột
- **team / proposer:** 2A202603116 / Nguyễn Quốc Thắng
- **evidence:** v06 f0–f19, cột đèn bên phải (x ≈ 1060–1150) và cột biển bên trái (x ≈ 185–210) / giữa (x ≈ 840–860). Edge case E02.
- **current_rule:** "Gán cụm đèn hoặc từng đèn theo cấu hình CVAT." Với biển, quy tắc không nói gì.
- **problem:** Đèn: HA và Thắng vẽ 1 box cho cả hộp đèn; Thức vẽ từng bóng (6–9 box/frame thay vì 2–3). Biển: HA và Thức vẽ từng biển; Thắng vẽ 1 box cho cả cụm. Kết quả ở v06: F1 `traffic_light` = 0,23, `traffic_sign` = 0,32.
- **proposed_rule:**
  - `traffic_light`: **1 box cho cả hộp đèn** (vỏ chứa các bóng của một hướng). Đèn đếm ngược gắn liền là một phần của hộp. Hai hộp đèn tách rời trên cùng cần là 2 box.
  - `traffic_sign`: **1 box cho từng biển**, kể cả khi nhiều biển chồng nhau trên cùng cột. Biển phụ (bảng chữ dưới biển chính) gán box riêng, `group` = `unknown`.
- **impact:** v06: Thức gộp ~6 box đèn mỗi frame thành 3 hộp; Thắng tách 2 box cụm biển thành 5–6 biển. Clip riêng: kiểm lại v08, v14.

## CR-2A202603116-03 · Cách vẽ vạch đôi
- **team / proposer:** 2A202603116 / Nguyễn Quốc Thắng
- **evidence:** v06 f0–f4, vạch vàng đôi ở góc dưới trái (x ≈ 345–460, y ≈ 617–720). Edge case E03.
- **current_rule:** v0 chỉ liệt kê `style = double_solid`, không nói vẽ 1 hay 2 polyline, đặt ở đâu.
- **problem:** HA vẽ 1 polyline ở mép trong; Thắng vẽ ở tâm; Thức vẽ 2 vạch `solid`/`white` kéo dài cả 20 frame. Kết quả: F1 `lane` = 0,04; độ lệch vạch 35 px (ngưỡng 5 px).
- **proposed_rule:** Vạch đôi (hai vạch song song cách nhau < 30 cm ngoài thực tế) vẽ **1 polyline ở tâm giữa hai vạch**, `style = double_solid` hoặc `solid_dashed`, `color` theo màu sơn. Track kết thúc ở frame cuối cùng còn thấy vạch.
- **impact:** `lane` ở v06: HA dời polyline (1 track); Thức thay 2 track bằng 1 track f0–4. Kiểm lại v14 nếu có vạch đôi.

## CR-2A202603116-04 · Khi nào ghi màu đèn `unknown` (dự phòng, gửi nếu còn thời gian)
- **team / proposer:** 2A202603116 / Nguyễn Quốc Thắng
- **evidence:** v06 f0–f19, đèn treo đếm ngược (box ≈ [1028,105,1150,147]) sáng xanh; v08 f14 ba đèn sáng xanh. Edge case E04.
- **current_rule:** "Màu đèn dùng red, yellow, green hoặc unknown."
- **problem:** Một người ghi `unknown` cho mọi đèn, kể cả đèn đang sáng rõ. kappa `traffic_light.color` = 0,00 dù khớp thô 72 %.
- **proposed_rule:** `unknown` **chỉ** dùng khi không thấy bóng nào sáng (đèn quay hướng khác, tắt, bị chói). Thấy bóng sáng thì ghi đúng màu của bóng đó. Đèn mũi tên ghi màu của mũi tên.
- **impact:** `traffic_light.color` ở v06 (Thức, ~25 nhãn-frame) và v08 (~102 nhãn-frame cần ghi lại màu).
