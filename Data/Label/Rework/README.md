# Rework clip riêng (sau Phiếu QC 2 lần 1)

Lần kiểm thứ nhất (`qc2_sheet_lan1.csv`) có lỗi chính 14/63 = 22,2 %, nên quyết định Rework. Lead sửa các file Round 1 và đặt kết quả ở đây, cùng tên file. Bản Round 1 trong `Data/Label/Round1/` giữ nguyên để đối chiếu.

**Cách sửa** (chỉ dùng hình vẽ của chính người gán):

| Lỗi | Cách sửa |
| --- | --- |
| QCV-24: `drivable` khoét quanh xe, `occluded` = 0 | YOLO11x phát hiện xe, người (conf ≥ 0,25). Bù phần giao giữa bao lồi của polygon và box xe; bật `occluded` khi xe che > 0,5 % polygon. Lane, crosswalk bật `occluded` khi xe che > 15 % / 5 % |
| QCV-22: đèn sáng rõ nhưng ghi `unknown`, hoặc flicker | Đọc bóng đang sáng bằng HSV, kiểm tra hình đốm. Lấp frame không đọc được bằng frame gần nhất, bỏ đoạn đổi màu < 2 frame. Chỉ áp cho track đang `unknown` hoặc flicker. Chỉ tự gán `red`, `green`, vì vỏ đèn sơn vàng ở v08, v09 bị nhận nhầm thành `yellow` |
| v07: sai lớp, thiếu thuộc tính | Xoá lane ở hẻm không có vạch; biển trên = `prohibitory`, biển dưới = `auxiliary` |
| v07: file dạng ảnh | Nối thành track, xuất CVAT for video 1.1 |
| v09: bỏ sót vạch f8–19 | Tách sơn trắng (V > 200, S < 40), fit đường thẳng trong hành lang quanh vạch thấy được. Thêm 4 track ở f17–19 (sau vạch qua đường), đã kiểm bằng mắt |

Đã kiểm bằng mắt từng nhóm sửa: drivable v07, v10, v12, v13, v14; màu đèn v08, v09; vạch v09. Kết quả kiểm lại: `qc2_sheet.csv` (0/62 lỗi chính).

**Chưa sửa** (cần người gán phán đoán): phạm vi `drivable` theo CR-05 ở v07, v08, v09, v14; biển tên đường (chờ CR-07).
