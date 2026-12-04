# Changelog guideline – nhóm 2A202603116

Mỗi dòng thay đổi ghi mã form đề xuất (Google Form của lớp). Mã `CR-2A202603116-xx` là mã nhóm; khi Form sinh mã thật thì ghi thêm vào cột `cr_id`. Trạng thái do coach điền: Approve / Reject / Need info.

**Ghi chú 04/12/2026, 23h:** không còn giờ học nên không có coach duyệt trước hạn nộp (0h). Tài liệu lớp không có link Google Form. Lead (Nguyễn Quốc Thắng) quyết định nhóm áp dụng 8 thay đổi dưới đây cho Round 2; 4 form nộp trong `cr_forms_submit.md`, ảnh bằng chứng ở `cr_evidence/`; mã form là mã nhóm ở cột "Mã form". Form nào coach trả về Reject thì xoá dòng đó khỏi v1 và sửa lại nhãn bị ảnh hưởng.

## v0 → v1 (sau Round 1, Task 5)

| # | Mục guideline | Thay đổi | Mã form | `cr_id` thật | Bằng chứng | Trạng thái |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 3 · `drivable` | "Vùng xe có thể di chuyển" → **toàn bộ mặt đường xe chạy được về mặt vật lý**, gồm làn ngược chiều và nhánh giao lộ; không theo chiều được phép đi | CR-2A202603116-05 | | v06 f0–19: F1 `drivable` 0,25 giữa 2 cách hiểu | Nhóm chốt áp dụng (lead); chưa có coach duyệt |
| 2 | 3 · `drivable` | Không gồm dải phân cách cứng, đảo giao thông có bó vỉa; 1 track mỗi clip, không khoét lỗ quanh xe | CR-2A202603116-05 | | v06, v14 | Nhóm chốt áp dụng (lead); chưa có coach duyệt |
| 3 | 3 · `traffic_light` | "Cụm đèn hoặc từng đèn" → **1 box cho mỗi vỏ đèn**, màu theo bóng đang sáng; đếm ngược gắn liền nằm trong box, đứng riêng thì không gán; ban đêm không ôm quầng sáng | CR-2A202603116-02 (gộp đề xuất CR-09 của Hoàng Anh) | | v06 f0–19: F1 đèn 0,32; v14 cột đèn 2 màu | Nhóm chốt áp dụng (lead); chưa có coach duyệt |
| 4 | 3 · `traffic_sign` | Thêm: **1 box cho từng biển**, kể cả biển chồng nhau trên một cột; biển phụ là box riêng | CR-2A202603116-02 | | v06 f0–19: F1 biển 0,16 | Nhóm chốt áp dụng (lead); chưa có coach duyệt |
| 5 | 2 · Quy tắc chung; 3 · đèn, biển | Thêm ngưỡng: chỉ gán đèn, biển khi cạnh ngắn ≥ 12 px; biển < 20 px ghi `group = unknown` | CR-2A202603116-01 | | v05 f0–19: F1 biển 0,00, đèn 0,27 | Nhóm chốt áp dụng (lead); chưa có coach duyệt |
| 6 | 2 · Quy tắc chung | Vật chạm mép ảnh: box ôm phần còn thấy; kết thúc track khi còn < 1/3 vật hoặc < 12 px; không đổi thuộc tính vì bị cắt | CR-2A202603116-01 (gộp đề xuất CR-10 của Hoàng Anh) | | v13 f0–4, v05 đèn ra mép trên | Nhóm chốt áp dụng (lead); chưa có coach duyệt |
| 7 | 5 · Che khuất | Điền số frame còn trống: che hoàn toàn ≤ 5 frame giữ ID, > 5 frame kết thúc track | CR-2A202603116-08 | | v05 f4–7 vạch bị taxi che | Nhóm chốt áp dụng (lead); chưa có coach duyệt |
| 8 | 5 · Che khuất; 3 · `drivable` | Cần gạt nước, mưa, chói đèn pha tính là bị che; vùng bị xe che vẫn trong polygon, bật `occluded` | CR-2A202603116-08 | | QCV-24 ở v07, v09, v13, v14 | Nhóm chốt áp dụng (lead); chưa có coach duyệt |

## Đề xuất chưa đưa vào v1

| Mã form | Chủ đề | Lý do |
| --- | --- | --- |
| CR-2A202603116-03 | Cách vẽ vạch đôi | Chưa gửi form |
| CR-2A202603116-04 | Khi nào ghi màu đèn `unknown` | Chưa gửi form |
| CR-2A202603116-06 | Kiểu vạch đổi dọc theo đường | Chưa gửi form |
| CR-2A202603116-07 | Biển tên đường, bảng quảng cáo | Chưa gửi form |

Form bị Reject: xoá dòng tương ứng khỏi v1 và ghi lại ở đây kèm nhận xét của coach.
