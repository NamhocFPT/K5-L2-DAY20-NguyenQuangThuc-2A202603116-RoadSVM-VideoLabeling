# Retro – nhóm 2A202603116 (bản nháp chung)

Mỗi người tự trả lời trên form của lớp; dưới đây là số liệu để dựa vào.

**1. Chỉ số nào làm nhóm bất ngờ nhất, vì sao?**
F1 `drivable` ở v06 giữa Nam và HA/Thắng chỉ **0,25**, trong khi `drivable` ở v05 đạt 0,92. Cả 4 người đều vẽ đúng mặt đường, nhưng đọc chữ "có thể di chuyển" theo hai cách: xe chạy được về mặt vật lý, hoặc được phép đi theo chiều xe. Bất ngờ thứ hai là kappa màu đèn v06 chỉ 0,26 dù tỉ lệ khớp thô 71–100 %, vì có người ghi `unknown` cho mọi đèn.

**2. Quy tắc nào trong guideline thay đổi nhiều nhất từ v0 sang v1?**
Quy tắc `drivable` (CR-05 + CR-08):
- v0: "vùng mặt đường mà phương tiện có thể di chuyển".
- v1: toàn bộ mặt đường xe chạy được về mặt vật lý, gồm làn ngược chiều và nhánh giao lộ; vùng bị xe che vẫn nằm trong polygon và bật `occluded`.

Khi kiểm Round 1, đây cũng là nhóm lỗi lớn nhất: 5/14 lỗi chính là drivable khoét quanh xe mà không bật `occluded`.

**3. Nếu thu thập lại dữ liệu, nhóm sẽ thay đổi gì?**
- **Nguồn:** ghi URL, giấy phép và `start_time` vào `sources.csv` ngay lúc tải video. Năm nay phải tìm lại link sau khi gán xong, và giấy phép chưa xác minh được nên lô dữ liệu phải Hold (QCD-25).
- **Loại cảnh:** ưu tiên tự quay ở Việt Nam. 5/10 clip là đường nước ngoài (Mỹ: v05, v08, v09, v10; Hàn Quốc: v11), 3 clip có chữ in đè lên hình; 9/10 clip lấy từ YouTube mà chưa kiểm giấy phép Creative Commons, 1 clip (v12) cắt từ TikTok không rõ chủ nên phải loại.
- **Overlap clip:** chọn một clip vạch mờ hoặc bị xe máy che nhiều thay cho v05 (vạch rõ ở New York), đúng yêu cầu "2 clip khó nhất" của đề.
- **Xuất file:** cả nhóm xuất CVAT for video 1.1 ngay từ Round 1. File dạng ảnh làm 3/6 cặp không đo được ID switch.
