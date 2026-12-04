# Đề xuất sửa guideline – Đỗ Hoàng Anh (2A202603187)

Nhóm 2A202603116.

---

## CR1 · Vật bị che bao lâu thì vẫn giữ ID?

**Bằng chứng**
- v13 f3–f5: cần gạt nước quét ngang kính, che biển và mặt đường.
- v14 f12–f19: xe máy che mặt đường.
- v05 f4–f7: taxi che vạch làn 4 frame.

**Quy tắc hiện tại**
Guideline v0 viết "bị che tối đa … frame thì giữ ID cũ", nhưng chỗ số frame bị bỏ trống.

**Vấn đề**
Vì không có con số nên mỗi người làm một kiểu:
- Vạch làn ở v05 bị che 4 frame: có người giữ ID cũ, có người tạo ID mới.
- Mình không bật `occluded` khi cần gạt nước hoặc xe che (QC bắt lỗi QCV-24).
- Ở v14, mình vẽ `drivable` khoét quanh xe máy thay vì giữ vùng bị che.

**Đề xuất**
1. Bị che **một phần**: vẫn vẽ đủ hình, bật `occluded`.
2. Bị che **hết, tối đa 5 frame** (1 giây): vẫn giữ ID cũ.
3. Bị che **hết, quá 5 frame**: kết thúc track. Nếu vật hiện lại thì tạo ID mới.
4. Cần gạt nước, giọt mưa, chói đèn pha cũng tính là "bị che".
5. `drivable` không khoét quanh xe. Vùng bị xe che vẫn nằm trong polygon và bật `occluded`.

**Ảnh hưởng**
- v13: bật `occluded` cho 3 track.
- v14: vẽ lại 1 track `drivable`.
- v05: gộp 1–2 track vạch làn bị tách.
- Kiểm lại clip đêm/mưa v11, v12.

---

## CR2 · Một cột có 2 đèn sáng cùng lúc thì gán thế nào?

**Bằng chứng**
v14 f0–f19, cột đèn giữa giao lộ:
- đèn đỏ (track #0) và đèn xanh ngay bên dưới (track #1) **sáng cùng lúc**;
- phía trên có thêm một bảng số đếm ngược.

**Quy tắc hiện tại**
- Guideline v0 chỉ viết "gán cụm đèn hoặc từng đèn".
- Chưa có quy tắc cho đèn mũi tên, đèn phụ hay bảng số đếm ngược đứng riêng.

**Vấn đề**
Cùng một cột đèn mà có 3 cách gán:
- 1 box cho cả cột: chỉ ghi được 1 màu, mất thông tin;
- 2 box, mỗi đèn một màu (mình làm cách này);
- bỏ đèn dưới vì nghĩ là đèn phụ.

Bảng số đếm ngược thì không có màu hợp lý để chọn nếu gán là `traffic_light`.

**Đề xuất**
1. Mỗi đèn có **vỏ riêng** (kể cả đèn mũi tên) là **1 box riêng**, ghi màu của chính đèn đó. Hai đèn khác màu sáng cùng lúc là bình thường, không phải lỗi.
2. Bảng số đếm ngược **đứng riêng** thì **không gán**.
3. Ban đêm, box ôm vỏ đèn hoặc bóng đèn, **không ôm quầng sáng loá** xung quanh.

**Ảnh hưởng**
- v14: giữ 2 box hiện có, kiểm lại kích thước box.
- v06: kiểm lại đèn treo có đếm ngược (2–4 track).

---

## CR3 · Vật bị mép ảnh cắt mất một phần thì gán thế nào?

**Bằng chứng**
- v13 f0–f4: biển chỉ dẫn trên cao (#0, #1) trôi dần ra mép trên.
- v13 f0–f1: biển #2 bị mép phải cắt.
- v05: đèn ra mép trên bị tách thành 2 track.

**Quy tắc hiện tại**
Guideline v0 chỉ viết "vật ra khỏi hình thì kết thúc track". Nhưng chưa nói khi vật mới ra **một phần** thì làm gì.

**Vấn đề**
Mỗi người dừng track ở một frame khác nhau, lệch nhau 1–3 frame, nên điểm đồng thuận bị giảm.

**Đề xuất**
1. Vật chạm mép ảnh: box chỉ ôm **phần còn thấy**, không vẽ ra ngoài ảnh.
2. Kết thúc track khi phần còn thấy **nhỏ hơn 1/3 vật** hoặc box **nhỏ hơn 12 px**.
3. Giữ nguyên thuộc tính (màu đèn, nhóm biển), không đổi sang `unknown` chỉ vì bị cắt.

**Ảnh hưởng**
- v13: kiểm lại 3 track biển.
- v05, v06: thống nhất frame kết thúc của đèn và biển giữa 4 người.
