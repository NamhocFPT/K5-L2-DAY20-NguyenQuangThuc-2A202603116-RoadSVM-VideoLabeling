# Báo cáo đồng thuận (IAA) – nhóm 2A202603116

**Người lập:** Nguyễn Quốc Thắng (Reviewer Round 1)
**Công cụ:** `iaa_video` (F1 Hungarian IoU ≥ 0,5; polyline: dải 20 px, IoU ≥ 0,3), CVAT for video 1.1
**Clip overlap:** v05 (vạch rõ, ngày, New York) · v06 (giao lộ có đèn, ngày, TP.HCM, nhiều xe máy)
**Người gán (4):** Đỗ Hoàng Anh (HA), Nguyễn Quốc Thắng, Nguyễn Quang Thức, Nguyễn Hoài Nam → 6 cặp mỗi clip, đủ 20 frame.

## 1. Đồng thuận v0 (Round 1)

Số liệu là trung bình 6 cặp người. Trong ngoặc là giá trị từng cặp, theo thứ tự HA–Thắng / HA–Thức / HA–Nam / Thắng–Thức / Thắng–Nam / Thức–Nam.

| Chỉ số | v05 | v06 | Ngưỡng | Đánh giá |
| --- | --- | --- | --- | --- |
| F1 micro (mọi lớp) | **0,60** (0,38 / 0,94 / 0,69 / 0,41 / 0,44 / 0,74) | **0,34** (0,30 / 0,52 / 0,26 / 0,33 / 0,35 / 0,31) | gần 1 | Thấp |
| F1 `crosswalk` | 0,93 | 0,92 | | Tốt |
| F1 `drivable` | 0,92 | **0,73** (cặp có Nam với HA/Thắng: 0,25) | | v06 thấp |
| F1 `lane` | 0,82 | **0,18** | | v06 rất thấp |
| F1 `traffic_light` | **0,27** | **0,32** | | Thấp |
| F1 `traffic_sign` | **0,00** (chỉ Thắng gán biển) | **0,16** (Nam không gán biển) | | Thấp nhất |
| Độ lệch đường vạch | 5,9 px (6,0 / 8,2 / 5,9 / 4,7 / 4,8 / 5,7) | 16,4 px (4 cặp ghép được) | ≤ 5 px | Chưa đạt |
| kappa `lane.color` | 1,00 | 0,50 (n ≤ 6) | ≥ 0,8 | v05 tốt |
| kappa `lane.style` | 0,50: 1,00 với HA, Thắng, Nam; 0,00 mọi cặp có Thức (khớp thô 44–57 %) | 0,50 (n ≤ 6) | ≥ 0,8 | Chưa đạt |
| kappa `traffic_light.color` | 0,50 (n ≤ 13) | **0,26** (khớp thô 71–100 %) | ≥ 0,8 | Chưa đạt |
| kappa `traffic_sign.group` | – | **0,33** (khớp thô 0 / 0 / 100 %) | ≥ 0,8 | Chưa đạt |
| ID switch (cặp đo được) | HA–Thắng 0 · HA–Nam 0 · Thắng–Nam 3 | HA–Thắng 0 · HA–Nam 0 · Thắng–Nam 1 | thấp | Tốt |
| ID switch (cặp có Thức) | không đo được | không đo được | | Thức xuất dạng ảnh (`<image>`), không có ID track |
| Flicker (HA / Thắng / Thức / Nam) | 0 / 3 / 0 / 0 | 0 / 0 / 0 / 1 | 0 | Thắng: đổi màu đèn ở v05; Nam: đèn treo v06 đổi `unknown` → `green` |

**Cách đọc:**
- `crosswalk` đồng thuận cao ở cả 2 clip; `drivable` cao ở v05. Bất đồng nằm ở **đèn, biển, vạch** và ở **phạm vi `drivable` tại giao lộ** (v06).
- Thắng là người duy nhất gán biển ở v05. Nam không gán biển ở cả 2 clip. Nam và Thắng gán thêm đèn nhỏ ở xa (rộng 6–15 px); HA và Thức chỉ gán đèn lớn gần camera.
- kappa thấp dù khớp thô 71–100 % là do có người chỉ dùng một giá trị (Thức để `color = unknown` cho mọi đèn). kappa trừ phần trùng do ngẫu nhiên nên tụt mạnh. Đây là bất đồng thật về quy tắc ghi màu.

## 2. Chỗ đồng thuận thấp nhất (đưa vào Task 5)

| # | Clip / frame | Lớp | F1 / kappa | Bốn người gán thế nào | Loại |
| --- | --- | --- | --- | --- | --- |
| 1 | v05 f0–19 | `traffic_sign`, `traffic_light` | F1 sign 0,00; light 0,27 | HA, Thức: chỉ 1 đèn lớn góc trên trái (f0–2), 0 biển. Nam: đèn lớn + 2 đèn xa (6–7 px), 0 biển. Thắng: 3–4 đèn + 3–5 biển nhỏ ở xa mỗi frame | **B**: v0 không có ngưỡng kích thước tối thiểu |
| 2 | v06 f0–19 | `traffic_light`, `traffic_sign` | F1 light 0,32; sign 0,16 | Đèn: HA, Thắng, Nam vẽ 1 box cho cả hộp đèn (2–3 đèn/frame); Thức vẽ từng bóng / mảnh (6–9 đèn/frame). Biển: HA, Thức vẽ từng biển; Thắng gom cụm biển trên cùng cột; Nam không gán | **B**: v0 ghi "gán cụm đèn hoặc từng đèn", đọc ra hai cách |
| 3 | v06 f0–6 | `lane` | F1 0,18; lệch 16 px | HA, Nam: vạch vàng đôi `double_solid`/`yellow` (lệch nhau 5,5 px); Thắng: cùng vạch nhưng vẽ ở tâm; Thức: 2 vạch `solid`/`white` suốt 20 frame. Nam vẽ thêm 1 vạch trắng f0–3 | **B** (vẽ vạch đôi bằng 1 hay 2 polyline, đặt ở đâu) + **A** (màu, kiểu sai) |
| 4 | v06 f0–19 | `drivable` | F1 0,25 (Nam với HA, Thắng); 0,90 (Nam–Thức) | HA, Thắng: toàn bộ mặt đường, kể cả chiều ngược lại và đường cắt ngang ở giao lộ. Thức, Nam: chỉ phần đường cùng chiều, từ vạch vàng đôi sang phải | **B**: v0 ghi "vùng mặt đường mà phương tiện có thể di chuyển", không rõ là được phép hay về mặt vật lý |

Chỗ 4 lộ ra khi có thêm nhãn của Nam. Bất đồng phụ (`lane.style` v05 của Thức, `traffic_sign.group` v06) được ghi trong `edge_cases.csv`.

## 3. Hạn chế của phép đo
- Thức xuất file dạng ảnh nên ID switch chỉ đo được ở 3/6 cặp. Đề nghị Round 2 mọi người xuất **CVAT for video 1.1** (`<track>`).
- Nhãn của Thắng bắt đầu từ pre-label 4 model rồi sửa bằng script, nên có thiên hướng gán nhiều vật nhỏ mà model bắt được.

## 4. Đồng thuận v1 (Round 2)

**File:** `Data/Label/Round2/{hoanganh,thang,thuc,nam}/` (v05, v06), đo bằng cùng `iaa_video`, cùng 6 cặp.

**Cách làm Round 2 (ghi rõ để đọc đúng số):**
- **Bước 1, cả 4 người:** lead áp máy móc các luật v1 đo được bằng số lên nhãn Round 1:
  - CR-02: gộp các box bóng đèn chồng nhau thành 1 vỏ.
  - CR-01: bỏ nhãn-frame đèn, biển có cạnh ngắn < 12 px; biển < 20 px ghi `group = unknown`.
  - CR-08: nối track vạch bị ngắt ≤ 5 frame.
  - File dạng ảnh của Thức được nối thành track.
- **Bước 2, cả 4 người (rework, chỉ dùng hình vẽ của chính người đó):**
  - CR-08: YOLO11x phát hiện xe, người; phần `drivable` bị khoét quanh xe được bù bằng bao lồi của polygon ∩ box xe; bật `occluded` khi xe che phần tử đường.
  - Màu đèn: đọc bóng đang sáng (HSV, kiểm tra hình đốm) cho track đang `unknown` hoặc flicker; chỉ tự gán `red`, `green` (vỏ đèn sơn vàng bị nhận nhầm nên không tự gán `yellow`).
- **Chỉ Thắng sửa thêm bằng tay:**
  - v05: bỏ đèn nằm trên tường f3–6, bảng trạm xe buýt, vật mờ bị gán là biển.
  - v06: bỏ logo, hoa trang trí; tách 2 cụm biển thành 6 biển.
- **Chưa sửa cho HA, Thức, Nam** (cần chính người gán vẽ lại): phạm vi `drivable` theo CR-05, tách cụm biển, gán biển còn thiếu. Không chép polygon của gold vào bản của họ, vì như vậy IAA và F1 so với gold sẽ cao giả.

| Chỉ số (trung bình 6 cặp) | v05 v0 → v1 | v06 v0 → v1 |
| --- | --- | --- |
| F1 micro | **0,60 → 0,67** | **0,34 → 0,39** |
| F1 `crosswalk` | 0,93 → 0,93 | 0,92 → 0,92 |
| F1 `drivable` | 0,92 → **0,56** | 0,73 → 0,69 |
| F1 `lane` | 0,82 → 0,82 | 0,18 → 0,17 |
| F1 `traffic_light` | 0,27 → **0,60** | 0,32 → 0,33 |
| F1 `traffic_sign` | 0,00 → 0,00 | 0,16 → **0,26** |
| Độ lệch đường vạch | 5,9 → 5,9 px | 16,4 → 15,3 px |
| kappa (trung bình mọi cặp × thuộc tính) | **0,67 → 0,83** | **0,38 → 0,56** |
| kappa `traffic_light.color` | 0,50 → **1,00** | 0,26 → **0,76** |
| kappa `traffic_sign.group` | – | 0,33 → 0,33 (HA–Thức 0,00 → 1,00; Thắng–Thức 1,00 → 0,00) |
| ID switch, 3 cặp không có Thức (đo được cả v0, v1) | 3 → **0** | 1 → **0** |
| ID switch, cả 6 cặp (v1 mới đo được cặp có Thức) | – → 6 (2 mỗi cặp có Thức) | – → 0 |
| Flicker (tổng 4 người) | 3 → **0** | 1 → 1 (Nam) |

Kappa v06 v0 tính lại bằng cùng script cho Round 1 là 0,38; mục 1 làm tròn thành 0,40.

**Cách đọc:**
- F1 micro: v05 +0,07, v06 +0,05.
  - Đèn v05 0,27 → 0,60, nhờ bỏ đèn < 12 px và gộp bóng thành vỏ.
  - Biển v06 0,16 → 0,26, nhờ tách cụm biển.
- Kappa tăng mạnh nhất ở màu đèn: v05 0,50 → 1,00, v06 0,26 → 0,76, vì đèn sáng rõ không còn bị ghi `unknown`.
- ID switch ở 3 cặp đo được: 3 → 0 và 1 → 0. Flicker: 4 → 1.
- `drivable` v05 giảm 0,92 → 0,56 vì hai cách vẽ chênh nhau về diện tích:
  - Thắng và Nam (sau khi bù vùng dưới taxi) phủ vùng bị xe che theo CR-08.
  - HA và Thức vẫn chỉ phủ làn ego. Phần này cần vẽ lại theo CR-05, không bù tự động được.
- Chưa cải thiện:
  - `lane` v06 0,17 (vạch đôi; form CR-03 chưa gửi).
  - `traffic_sign` v05 0,00: chỉ Thắng gán 46 nhãn-frame biển 12–20 px.
  - `drivable` v06: cặp có Nam 0,25, vì Nam chưa mở rộng theo CR-05.
- 6 ID switch ở v05 cặp có Thức là do nối file dạng ảnh thành track, không phải do Thức đổi ID.

## 5. Team-gold (v05, v06)

**File:** `Data/Label/Round2/gold/v05_gold.xml`, `v06_gold.xml` (CVAT for video 1.1).

**Cách chốt:**
- `crosswalk`, `lane`, `traffic_light`, `traffic_sign`: bỏ phiếu ở từng frame. Một nhãn được giữ khi **≥ 2/4 người** có hình khớp nhau (box, polygon IoU ≥ 0,5; vạch IoU dải 20 px ≥ 0,3).
  - Box: lấy trung vị toạ độ. Vạch, polygon: lấy hình khớp với các hình còn lại nhiều nhất.
  - Thuộc tính lấy theo đa số; trong một track giữ một giá trị, ưu tiên giá trị đã biết hơn `unknown`.
- `drivable`: **không bỏ phiếu**, lấy polygon đúng luật v1 (CR-05 toàn mặt đường, CR-08 không khoét quanh xe) từ bản Round 2 của Thắng (đã bù vùng dưới xe). Ở v06, bản này khớp với HA (F1 1,00).
- Các hình gold được nối qua frame thành track. Bỏ track 1 frame chỉ có 2/4 người đồng ý (v06: 4 track). Gộp đèn lớn v05 f0–2 (4/4 người đồng ý) thành 1 track.
- Kết quả: v05 có 5 track / 67 nhãn-frame; v06 có 21 track / 187 nhãn-frame. Đã xem bằng mắt ở f0, 2, 6, 12, 18.

**Từng người so với team-gold** (F1 micro v05 / v06):

| Người | v05 | v06 | Trung bình | Lớp kéo F1 xuống |
| --- | --- | --- | --- | --- |
| HA | 0,67 | 0,79 | 0,73 | `drivable` v05 0,05 |
| Thắng | 0,58 | 0,62 | 0,60 | `traffic_sign` v05 0,00; `lane` v06 0,14 |
| Thức | 0,70 | 0,67 | 0,69 | `drivable` v05 0,00; `lane` v06 0,33 |
| Nam | 0,73 | 0,47 | 0,60 | `drivable` v06 0,25; `traffic_sign` v06 0,00 |
| **Nhóm** | 0,67 | 0,64 | **0,65** | |

Theo thang chấm (≤ 0,50 được 0 điểm, ≥ 0,85 được 13 điểm), F1 0,65 ứng với khoảng 5,6/13. Muốn tăng điểm thật, HA và Thức cần vẽ lại `drivable` v05, Nam vẽ lại `drivable` v06 theo CR-05 và gán biển v06; đây là các lớp chênh nhiều nhất.

## Phụ lục – F1 theo lớp từng cặp (v0)

Thứ tự cặp: HA–Thắng / HA–Thức / HA–Nam / Thắng–Thức / Thắng–Nam / Thức–Nam. Dấu "–" là cả hai người không gán lớp đó.

| Lớp | v05 | v06 |
| --- | --- | --- |
| crosswalk | 1,00 / 1,00 / 0,86 / 1,00 / 0,86 / 0,86 | 0,95 / 1,00 / 0,88 / 0,95 / 0,84 / 0,88 |
| drivable | 0,70 / 1,00 / 1,00 / 0,85 / 0,95 / 1,00 | 1,00 / 1,00 / 0,25 / 1,00 / 0,25 / 0,90 |
| lane | 0,72 / 0,90 / 0,83 / 0,76 / 0,76 / 0,93 | 0,00 / 0,12 / 0,50 / 0,00 / 0,13 / 0,32 |
| traffic_light | 0,03 / 1,00 / 0,14 / 0,03 / 0,26 / 0,14 | 0,18 / 0,27 / 0,18 / 0,26 / 0,73 / 0,30 |
| traffic_sign | 0,00 / – / – / 0,00 / 0,00 / – | 0,10 / 0,63 / 0,00 / 0,22 / 0,00 / 0,00 |
| **micro** | 0,38 / 0,94 / 0,69 / 0,41 / 0,44 / 0,74 | 0,30 / 0,52 / 0,26 / 0,33 / 0,35 / 0,31 |
