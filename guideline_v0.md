# GUIDELINE V0 — ROAD/SVM VIDEO ANNOTATION

**Nhóm:** 2A202603116  
**Ngày:** 04/12/2026  
**Người soạn:** Nguyễn Quang Thức  
**Người kiểm tra:** Nguyễn Quốc Thắng (Reviewer)  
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
- Khi vật thể ra khỏi hình, kết thúc track.
- Nếu vật thể xuất hiện lại và chắc chắn là vật thể cũ, tiếp tục dùng ID cũ; nếu không chắc chắn, mở ID mới và ghi vào `edge-case log`.
- Chỉ thay đổi thuộc tính khi ngoài thực tế có thay đổi. Không để thuộc tính nhảy qua lại giữa hai frame liên tiếp.
- Ưu tiên vẽ keyframe rồi dùng nội suy; chỉ sửa những frame bị lệch.

## 3. Quy tắc từng lớp

### `drivable`

- Gán vùng mặt đường mà phương tiện có thể di chuyển.
- Không gán vỉa hè, dải phân cách, nhà cửa, cây cối hoặc vùng ngoài mặt đường.
- Vùng bị xe che vẫn duy trì polygon nếu có thể suy ra hợp lý và đánh dấu `occluded`.
- Với hẻm không có vạch, vẫn gán `drivable` nếu nhận diện được vùng xe chạy.

### `lane`

- Gán vạch làn nhìn thấy trên mặt đường.
- Vạch bị xe che một phần nhưng xác định được là cùng một vạch thì giữ ID cũ.
- Không gán vết nứt, bóng đổ, vạch phản chiếu hoặc vạch không thuộc mặt đường.
- Khi vạch biến mất hoàn toàn và không thể xác định vị trí tiếp tục, kết thúc track.

### `traffic_light`

- Gán cụm đèn hoặc từng đèn theo cấu hình CVAT.
- Màu đèn dùng: `red`, `yellow`, `green` hoặc `unknown`.
- Chỉ đổi màu khi màu đèn thay đổi thật ngoài thực tế.
- Đèn bị che một phần nhưng vẫn xác định được thì giữ ID và đánh dấu `occluded`.
- Không gán đèn trang trí hoặc đèn xe.

### `traffic_sign`

- Gán biển báo nhìn thấy rõ bằng bounding box.
- Ghi nhóm biển nếu xác định được; nếu không đủ rõ, dùng `unknown`, không đoán.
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
- Nếu bị che tối đa … frame nhưng chắc chắn là vật cũ: giữ ID cũ.
- Nếu bị che hoàn toàn hoặc không thể xác định: kết thúc track và ghi vào `edge-case log`.
- Không suy đoán hình dạng hoặc thuộc tính khi không có đủ bằng chứng.

## 6. Edge cases cần theo dõi

Ghi vào `edge-case log` các trường hợp vạch bị xe máy che gần như toàn bộ, đèn quá nhỏ hoặc không rõ màu, biển báo bị chói/mờ, hẻm không có vạch, vạch qua đường bị đứt và các vật thể khó phân biệt giữa `lane` với `crosswalk`.

Mỗi ca phải ghi: **clip, frame, mô tả, cách gán của từng người và đề xuất xử lý**.

## 7. Kiểm tra và cập nhật

Sau Round 1, nhóm kiểm tra ID switch, flicker, độ giật hình vẽ và thời điểm bắt đầu/kết thúc track. Mọi thay đổi guideline phải gửi qua form đề xuất sửa guideline và ghi mã form vào `guideline_v1`/`changelog`.

**Người soạn:** Nguyễn Quang Thức  
**Người kiểm tra:** Nguyễn Quốc Thắng  
**Mã thay đổi:** Chưa có — bản v0.
