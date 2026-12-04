# Form đề xuất sửa guideline – bản gửi (nhóm 2A202603116)

Gộp đề xuất của cả nhóm: `cr_forms_draft.md` (Thắng CR-01…05, Nam CR-06, CR-07) và `cr_forms_dohoanganh.md` (Hoàng Anh, đổi số thành CR-08…10).

**Cách gửi:**
1. Chép từng ô dưới đây vào cột cùng tên của Google Form lớp. `cr_id` do Form tự sinh: ghi lại mã thật vào bảng cuối file và vào cột `form_id` của `edge_cases.csv`.
2. Ảnh bằng chứng: chụp đúng clip + frame ở cột `evidence`, **làm mờ biển số và mặt người** trước khi đính kèm (QCD-26).
3. Đề bài cần **≥ 3 form, ≥ 1 được duyệt**. Gửi 4 form ưu tiên trước. Sửa guideline mà không qua form bị trừ 5 điểm.

## Bảng tổng hợp 10 đề xuất

| Mã nhóm | Chủ đề | Người đề xuất | Bằng chứng IAA | Gửi |
| --- | --- | --- | --- | --- |
| CR-05 | Phạm vi `drivable` ở giao lộ | Thắng | F1 `drivable` v06 = 0,25 giữa 2 cách hiểu | **Ưu tiên 1** |
| CR-02 (+ CR-09) | Đèn, biển gắn chung một cột | Thắng, Hoàng Anh | F1 v06: đèn 0,32, biển 0,16 | **Ưu tiên 2** |
| CR-01 (+ CR-10) | Ngưỡng kích thước; vật bị mép ảnh cắt | Thắng, Hoàng Anh | F1 `traffic_sign` v05 = 0,00 | **Ưu tiên 3** |
| CR-08 | Vật bị che: giữ ID, `occluded` | Hoàng Anh | QCV-24 ở v07, v09, v13, v14; v0 để trống số frame | **Ưu tiên 4** |
| CR-03 | Cách vẽ vạch đôi | Thắng | F1 `lane` v06 = 0,18; lệch 16 px | Dự phòng |
| CR-04 | Khi nào ghi màu đèn `unknown` | Thắng | kappa `traffic_light.color` v06 = 0,26 | Dự phòng |
| CR-06 | Kiểu vạch đổi dọc theo đường | Nam | E15 (v10), chưa có số IAA | Dự phòng |
| CR-07 | Biển tên đường, bảng quảng cáo | Nam | E08 (v08), chưa có số IAA | Dự phòng |
| CR-09 | Nhiều đèn trên một cột, đèn đếm ngược | Hoàng Anh | Gộp vào CR-02 | – |
| CR-10 | Vật bị mép ảnh cắt | Hoàng Anh | Gộp vào CR-01 | – |

---

## Ưu tiên 1 · CR-05 · Phạm vi `drivable` ở giao lộ

| Cột | Nội dung |
| --- | --- |
| team | 2A202603116 |
| proposer | Nguyễn Quốc Thắng |
| evidence | v06 f0–f19 (giao lộ TP.HCM): phần đường ngược chiều bên trái vạch vàng đôi và nhánh đường cắt ngang phía trước. Ảnh: v06 f0, f10 chồng polygon của 4 người. |
| current_rule | "Gán vùng mặt đường mà phương tiện có thể di chuyển." |
| problem | "Có thể di chuyển" đọc ra hai cách. 2 người vẽ toàn bộ mặt đường (polygon ~270–310 nghìn px²); 2 người chỉ vẽ phần cùng chiều, từ vạch vàng đôi sang phải (~85–165 nghìn px²). F1 `drivable` giữa hai cách chỉ 0,25; trung bình v06 = 0,73, trong khi v05 (không có làn ngược chiều) đạt 0,92. |
| proposed_rule | `drivable` = toàn bộ mặt đường xe chạy được về mặt vật lý trong khung hình, gồm làn ngược chiều, nhánh giao lộ, vạch qua đường. Vùng bị xe che vẫn nằm trong polygon và bật `occluded`. Không gồm vỉa hè, dải phân cách cứng, đảo giao thông có bó vỉa. Chiều được phép đi không tính vào lớp này. |
| impact | `drivable` v06: 2/4 người mở rộng polygon ở 20 frame (2 track). Clip riêng kiểm lại: v07, v08, v09, v14 (≈ 4 track). |

## Ưu tiên 2 · CR-02 · Đèn và biển gắn chung một cột (gộp CR-09 của Hoàng Anh)

| Cột | Nội dung |
| --- | --- |
| team | 2A202603116 |
| proposer | Nguyễn Quốc Thắng, Đỗ Hoàng Anh |
| evidence | v06 f0–f19: cột đèn bên phải (x ≈ 1060–1150), cụm biển cột trái (x ≈ 185–210) và cột giữa (x ≈ 840–860). v14 f0–f19: cột đèn có đèn đỏ và đèn xanh sáng cùng lúc, kèm bảng đếm ngược. |
| current_rule | "Gán cụm đèn hoặc từng đèn theo cấu hình CVAT." Không có quy tắc cho biển chung cột, đèn mũi tên, bảng đếm ngược. |
| problem | Đèn: 3 người vẽ 1 box cho cả hộp đèn, 1 người vẽ từng bóng (6–9 box/frame thay vì 2–3). Biển: 2 người vẽ từng biển, 1 người gom cả cụm, 1 người không gán. F1 v06: `traffic_light` 0,32, `traffic_sign` 0,16. |
| proposed_rule | `traffic_light`: 1 box cho mỗi vỏ đèn (kể cả đèn mũi tên), ghi màu bóng đang sáng của chính vỏ đó; hai vỏ khác màu sáng cùng lúc là bình thường. Bảng đếm ngược gắn liền vỏ thì nằm trong box; đứng riêng thì không gán. Ban đêm box ôm vỏ hoặc bóng, không ôm quầng sáng. `traffic_sign`: 1 box cho từng biển, kể cả biển chồng nhau trên cùng cột; biển phụ dưới biển chính là box riêng. |
| impact | v06: 1 người gộp ~6 box đèn/frame thành 3; 1 người tách 2 box cụm thành 5–6 biển; 1 người bổ sung 5–8 biển. v14: giữ 2 box, kiểm kích thước. Kiểm lại v08. |

## Ưu tiên 3 · CR-01 · Ngưỡng kích thước và vật bị mép ảnh cắt (gộp CR-10 của Hoàng Anh)

| Cột | Nội dung |
| --- | --- |
| team | 2A202603116 |
| proposer | Nguyễn Quốc Thắng, Đỗ Hoàng Anh |
| evidence | v05 f0–f19: đèn, biển nhỏ ở cuối đại lộ (box rộng 6–40 px). v06: biển tròn viền đỏ ≈ 15 px. v13 f0–f4: biển trên cao trôi dần ra mép trên. |
| current_rule | "Gán biển báo nhìn thấy rõ bằng bounding box." "Khi vật thể ra khỏi hình, kết thúc track." Không có ngưỡng kích thước, không nói khi vật ra khỏi hình một phần. |
| problem | "Nhìn thấy rõ" đọc ra nhiều cách: 2 người không gán vật nhỏ ở xa, 1 người gán đèn xa 6–7 px nhưng không gán biển, 1 người gán mọi đèn, biển. F1 v05: `traffic_sign` 0,00, `traffic_light` 0,27. Frame kết thúc track của vật ra mép ảnh lệch nhau 1–3 frame giữa các người. |
| proposed_rule | Chỉ gán `traffic_light` / `traffic_sign` khi cạnh ngắn của box ≥ 12 px (ảnh 1280 px). Cạnh ngắn < 20 px thì `group` ghi `unknown` (đèn: ghi màu nếu thấy rõ bóng sáng). Vật chạm mép ảnh: box chỉ ôm phần còn thấy; kết thúc track khi phần còn thấy < 1/3 vật hoặc < 12 px. Không đổi thuộc tính chỉ vì bị cắt. Vật dưới ngưỡng không tính là bỏ sót. |
| impact | v05: 1 người xoá 5–7 track, 1 người xoá 2 track đèn xa. v06: 1–2 track. v13: kiểm lại 3 track biển. Clip riêng: v08, v10. |

## Ưu tiên 4 · CR-08 · Vật bị che: giữ ID và `occluded` (Hoàng Anh)

| Cột | Nội dung |
| --- | --- |
| team | 2A202603116 |
| proposer | Đỗ Hoàng Anh |
| evidence | v05 f4–f7: taxi che vạch làn 4 frame. v13 f3–f5: cần gạt nước che biển và mặt đường. v14 f12–f19: xe máy che mặt đường. |
| current_rule | "Nếu bị che tối đa … frame nhưng chắc chắn là vật cũ: giữ ID cũ." (số frame để trống); "Vùng bị xe che vẫn duy trì polygon nếu có thể suy ra hợp lý và đánh dấu `occluded`." |
| problem | Không có con số nên vạch bị che 4 frame ở v05 người giữ ID, người mở ID mới. Phiếu QC Round 1 bắt lỗi QCV-24 (`occluded` = 0 khi bị che, polygon khoét quanh xe) ở v07, v09, v13, v14. |
| proposed_rule | Bị che một phần: vẽ đủ hình, bật `occluded`. Bị che hết ≤ 5 frame (1 s): giữ ID cũ, các frame bị che đánh `outside` hoặc giữ hình nội suy với `occluded`. Bị che hết > 5 frame: kết thúc track, hiện lại thì mở ID mới. Cần gạt nước, giọt mưa, chói đèn pha tính là bị che. `drivable` không khoét quanh xe. |
| impact | v13: bật `occluded` 3 track. v14: vẽ lại 1 track `drivable`. v05: gộp 1–2 track vạch. v07, v09: bật `occluded` cho `drivable`. |

---

## Theo dõi kết quả gửi (điền sau khi gửi)

**04/12/2026, 23h:** tài liệu lớp không có link Google Form, ngoài giờ học không liên hệ được coach. Nhóm nộp 4 form ưu tiên **trong file này** (đủ các cột của Form lớp), `cr_id` dùng mã nhóm `CR-2A202603116-xx`. Ảnh bằng chứng đã làm mờ nằm ở `cr_evidence/`. Khi có link, Guideline owner chép nguyên văn lên Google Form và ghi thêm mã Form sinh ra.

| Mã nhóm | `cr_id` thật (Form sinh) | Người gửi | Ngày giờ | Coach: Approve / Reject / Need info | Ghi chú coach |
| --- | --- | --- | --- | --- | --- |
| CR-05 | CR-2A202603116-05 (mã nhóm) | Nguyễn Quốc Thắng | 04/12/2026 23h, nộp trong repo | Chưa có (ngoài giờ học) | Ảnh: `cr_evidence/CR-05_v06_f10_drivable.jpg` |
| CR-02 | CR-2A202603116-02 (mã nhóm) | Nguyễn Quốc Thắng | 04/12/2026 23h, nộp trong repo | Chưa có (ngoài giờ học) | Ảnh: `cr_evidence/CR-02_v06_f0_bien_chung_cot.jpg` |
| CR-01 | CR-2A202603116-01 (mã nhóm) | Nguyễn Quốc Thắng | 04/12/2026 23h, nộp trong repo | Chưa có (ngoài giờ học) | Ảnh: `cr_evidence/CR-01_v05_f10_den_bien_nho.jpg` |
| CR-08 | CR-2A202603116-08 (mã nhóm) | Nguyễn Quốc Thắng | 04/12/2026 23h, nộp trong repo | Chưa có (ngoài giờ học) | Ảnh: `cr_evidence/CR-08_v14_f10_drivable_khoet.jpg` |
