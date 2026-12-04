# GUIDELINE V1 — ROAD/SVM VIDEO ANNOTATION

**Nhóm:** 2A202603116  
**Ngày:** 04/12/2026  
**Người soạn:** Nguyễn Quang Thức  
**Người kiểm tra:** Nguyễn Quốc Thắng (Reviewer)  
**Phiên bản:** v1, cập nhật sau Round 1 (Task 5). Mỗi thay đổi so với v0 ghi mã form trong ngoặc vuông; chi tiết ở `changelog.md`.  
**Trạng thái:** các thay đổi đang **chờ coach duyệt**; form nào bị Reject thì quay về quy tắc v0 tương ứng.  
**Phạm vi:** 10 clip giao thông Việt Nam, mỗi clip 20 frame liên tiếp.

## 1. Các lớp nhãn theo đề bài

Guideline Road v2.0 có 9 lớp phần tử đường được phép gán:

1. `lane`: vạch làn, vẽ polyline.
2. `road_curb`: mép đường.
3. `crosswalk`: vạch qua đường.
4. `drivable`: vùng xe chạy được, vẽ polygon.
5. `traffic_light`: đèn giao thông, vẽ bounding box và thuộc tính màu.
6. `traffic_sign`: biển báo giao thông, vẽ bounding box và thuộc tính nhóm biển.
7. `stop_line`: vạch dừng.
8. `road_arrow`: mũi tên trên mặt đường.
9. `road_text`: chữ trên mặt đường.

Theo yêu cầu của lab, nhóm chọn 5 lớp chính để thực hiện trong Round 1 và Round 2:

1. `drivable`: vùng mặt đường xe có thể chạy, vẽ polygon.
2. `lane`: vạch phân làn hoặc đường kẻ làn, vẽ polyline.
3. `traffic_light`: đèn giao thông, vẽ bounding box và ghi màu đèn.
4. `traffic_sign`: biển báo giao thông, vẽ bounding box và ghi nhóm biển nếu nhận diện được.
5. `crosswalk`: vạch qua đường, vẽ theo quy định của CVAT.

Các lớp chưa chọn trong v0 là `road_curb`, `stop_line`, `road_arrow` và `road_text`; không gán các lớp này trong task của nhóm nếu chưa có quyết định cập nhật guideline.

Lý do chọn: 5 lớp được chọn xuất hiện trực tiếp trong cảnh giao thông Việt Nam và phù hợp để đánh giá ID switch, flicker và độ ổn định của nhãn video.

## 2. Quy tắc chung

- Chỉ gán các phần tử thuộc 5 lớp trên; không gán xe, người đi bộ hoặc xe đạp.
- Mỗi vật thể giữ nguyên một ID trong suốt thời gian còn xuất hiện trong clip.
- Khi vật thể ra khỏi hình, kết thúc track. Vật chạm mép ảnh: box chỉ ôm phần còn thấy, không vẽ ra ngoài ảnh; kết thúc track khi phần còn thấy nhỏ hơn 1/3 vật hoặc cạnh ngắn nhỏ hơn 12 px. Không đổi thuộc tính chỉ vì vật bị cắt. **[CR-01]**
- Ngưỡng kích thước: chỉ gán `traffic_light` và `traffic_sign` khi cạnh ngắn của box ≥ 12 px (ảnh rộng 1280 px). Vật dưới ngưỡng không gán và không tính là bỏ sót. **[CR-01]**
- Nếu vật thể xuất hiện lại và chắc chắn là vật thể cũ, tiếp tục dùng ID cũ; nếu không chắc chắn, mở ID mới và ghi vào `edge-case log`.
- Chỉ thay đổi thuộc tính khi ngoài thực tế có thay đổi. Không để thuộc tính nhảy qua lại giữa hai frame liên tiếp.
- Ưu tiên vẽ keyframe rồi dùng nội suy; chỉ sửa những frame bị lệch.

## 3. Quy tắc từng lớp

### `drivable`

- Gán **toàn bộ mặt đường mà xe chạy được về mặt vật lý** trong khung hình, gồm cả làn ngược chiều, nhánh đường ở giao lộ và phần vạch qua đường. Chiều được phép đi **không** tính vào lớp này. **[CR-05]**
- Mỗi clip 1 track `drivable`; polygon không khoét lỗ quanh xe, người. **[CR-05, CR-08]**
- Không gán vỉa hè, dải phân cách cứng, đảo giao thông có bó vỉa, nhà cửa, cây cối hoặc vùng ngoài mặt đường. **[CR-05]**
- Vùng bị xe che vẫn nằm trong polygon (suy ra mép đường hợp lý) và bật `occluded` ở các frame có xe che. **[CR-08]**
- Với hẻm không có vạch, vẫn gán `drivable` nếu nhận diện được vùng xe chạy.

### `lane`

- Gán vạch làn nhìn thấy trên mặt đường.
- Vạch bị xe che một phần nhưng xác định được là cùng một vạch thì giữ ID cũ.
- Không gán vết nứt, bóng đổ, vạch phản chiếu hoặc vạch không thuộc mặt đường.
- Khi vạch biến mất hoàn toàn và không thể xác định vị trí tiếp tục, kết thúc track.

### `traffic_light`

- **1 box cho mỗi vỏ đèn** (hộp chứa các bóng của một hướng, kể cả đèn mũi tên). Không vẽ box riêng cho từng bóng trong cùng vỏ. Hai vỏ đèn tách rời trên cùng một cột là 2 box. **[CR-02]**
- Màu ghi theo bóng đang sáng của chính vỏ đó; hai vỏ khác màu sáng cùng lúc là bình thường. **[CR-02]**
- Bảng số đếm ngược gắn liền vỏ đèn thì nằm trong box của đèn; bảng đếm ngược đứng riêng thì không gán. Ban đêm box ôm vỏ hoặc bóng đèn, không ôm quầng sáng. **[CR-02]**
- Màu đèn dùng: `red`, `yellow`, `green` hoặc `unknown`.
- Chỉ đổi màu khi màu đèn thay đổi thật ngoài thực tế.
- Đèn bị che một phần nhưng vẫn xác định được thì giữ ID và đánh dấu `occluded`.
- Không gán đèn trang trí hoặc đèn xe.

### `traffic_sign`

- Gán biển báo bằng bounding box khi cạnh ngắn ≥ 12 px. **[CR-01]**
- **1 box cho từng biển**, kể cả khi nhiều biển chồng nhau trên cùng một cột. Biển phụ (bảng chữ dưới biển chính) là một box riêng. **[CR-02]**
- Ghi nhóm biển nếu xác định được; nếu không đủ rõ, dùng `unknown`, không đoán. Biển có cạnh ngắn < 20 px mặc định `unknown`. **[CR-01]**
- Biển bị che một phần vẫn giữ ID nếu nhận diện được là cùng biển.
- Không gán bảng quảng cáo, biển số xe hoặc chữ trên cửa hàng.

### `crosswalk`

- Gán các vạch qua đường thuộc mặt đường.
- Các vạch bị xe che nhưng còn xác định được vị trí thì giữ cùng ID.
- Không gán vạch trang trí, vết sơn không liên quan hoặc bóng sáng trên đường.

## 4. Vùng không gán

Không gán nhãn cho xe máy, ô tô, xe tải, xe buýt, xe đạp, người đi bộ, chữ giờ/tốc độ/GPS, watermark, biển số xe, khuôn mặt, nắp capo, vết bẩn trên kính, bóng đổ và các vùng quá mờ không thể xác định chắc chắn.

## 5. Quy tắc xử lý che khuất

- Vật thể còn nhận diện được và bị che một phần: giữ track và đánh dấu `occluded`.
- Bị che **hoàn toàn tối đa 5 frame** (1 giây ở 5 fps) và chắc chắn là vật cũ: giữ ID cũ. **[CR-08]**
- Bị che hoàn toàn **quá 5 frame**: kết thúc track; nếu vật hiện lại thì mở ID mới và ghi vào `edge-case log`. **[CR-08]**
- Cần gạt nước, giọt mưa, chói đèn pha cũng tính là bị che: bật `occluded`. **[CR-08]**
- Không suy đoán hình dạng hoặc thuộc tính khi không có đủ bằng chứng.

## 6. Edge cases cần theo dõi

Ghi vào `edge-case log` các trường hợp vạch bị xe máy che gần như toàn bộ, đèn quá nhỏ hoặc không rõ màu, biển báo bị chói/mờ, hẻm không có vạch, vạch qua đường bị đứt và các vật thể khó phân biệt giữa `lane` với `crosswalk`.

Mỗi ca phải ghi: **clip, frame, mô tả, cách gán của từng người và đề xuất xử lý**.

## 7. Kiểm tra và cập nhật

Sau Round 1, nhóm kiểm tra ID switch, flicker, độ giật hình vẽ và thời điểm bắt đầu/kết thúc track. Mọi thay đổi guideline phải gửi qua form đề xuất sửa guideline và ghi mã form vào `guideline_v1`/`changelog`.

**Mã thay đổi v0 → v1:** CR-2A202603116-01, -02, -05, -08 (xem `changelog.md`).
**Chưa đưa vào v1** (chưa gửi form): CR-03 vạch đôi, CR-04 màu đèn `unknown`, CR-06 kiểu vạch đổi dọc đường, CR-07 biển tên đường. Nếu gửi và được duyệt thì đưa vào v1.1.
