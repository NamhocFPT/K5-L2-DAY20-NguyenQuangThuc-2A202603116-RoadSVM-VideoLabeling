# CVAT offline và Colab để pre-label YOLO/SAM

> Notebook `colab_prelabel_yolo_sam.ipynb` hiện dùng chế độ độc lập: không cần kết nối CVAT, chỉ xuất file `prelabel_yolo.xml` để import thủ công vào CVAT. Các phần tunnel/API bên dưới chỉ là phương án nâng cao, không cần dùng cho bài này.

## 1. Kiến trúc

```text
CVAT local :8080  <── public tunnel ──>  Google Colab GPU
       ▲                                      │
       └──── annotation import/API ──────────┘
```

CVAT local không thể được Colab truy cập trực tiếp qua `localhost`. Cần dùng tunnel tạm thời như Cloudflare Tunnel hoặc ngrok.

## 2. Kiểm tra CVAT local

Mở trên máy chạy CVAT:

```powershell
Invoke-WebRequest http://localhost:8080/api/server/about
```

Đăng nhập CVAT và tạo task trước. Với bài Day 20, mỗi clip nên là một task gồm đúng 20 frame.

## 3. Mở tunnel từ máy chạy CVAT

Ví dụ với Cloudflare Tunnel:

```powershell
cloudflared tunnel --url http://localhost:8080
```

Giữ cửa sổ này chạy. Lấy URL dạng `https://....trycloudflare.com` được in ra và dùng URL đó trong Colab.

Không chia sẻ URL tunnel hoặc tài khoản CVAT công khai. Khi làm xong, dừng tunnel.

## 4. Cài môi trường trong Colab

Chọn `Runtime → Change runtime type → T4 GPU`, sau đó chạy:

```python
!pip install -q ultralytics opencv-python-headless requests pillow
```

Kiểm tra GPU:

```python
import torch
print(torch.cuda.is_available())
```

## 5. Mô hình nên dùng cho bài này

- YOLO: dùng cho `traffic_light` và `traffic_sign` dạng bounding box.
- SAM/SAM2: dùng để refine mask sau khi có box/điểm từ YOLO hoặc người gán nhãn.
- `lane`, `drivable`, `crosswalk`: YOLO COCO thông thường không nhận diện được. Cần model chuyên biệt như YOLOP/CLRNet/SegFormer hoặc gán thủ công.

Vì model YOLO COCO không có đầy đủ lớp giao thông Việt Nam, phải kiểm tra và sửa pre-label trước khi dùng. Không được coi kết quả model là nhãn cuối.

## 6. Kết nối từ Colab

```python
CVAT_URL = "https://THAY_BANG_URL_TUNNEL.trycloudflare.com"
CVAT_USER = "ten_dang_nhap_cvat"
CVAT_PASSWORD = "mat_khau_cvat"

import requests

session = requests.Session()
r = session.post(
    f"{CVAT_URL}/api/auth/login",
    json={"username": CVAT_USER, "password": CVAT_PASSWORD},
    timeout=30,
)
r.raise_for_status()
print("Đăng nhập CVAT thành công")
```

Không ghi mật khẩu thật vào notebook đã chia sẻ. Nên nhập bằng `getpass` khi chạy.

## 7. Quy trình pre-label

1. Lấy ID task/clip từ CVAT API.
2. Tải 20 frame của task về Colab.
3. Chạy YOLO trên từng frame.
4. Đổi tên lớp model về đúng label của task.
5. Xuất kết quả theo định dạng CVAT.
6. Import annotation vào task với tùy chọn giữ lại bản gốc.
7. Kiểm tra thủ công các track, ID, thuộc tính màu đèn và vùng bị che.

Đối với SAM/SAM2, nên dùng sau YOLO: lấy bounding box YOLO làm prompt cho SAM để tạo mask, sau đó chuyển mask/polygon về CVAT. SAM không tự hiểu `lane`, `drivable` hay nhóm biển Việt Nam nếu không có prompt/model phù hợp.

## 8. Cách làm phù hợp với bài Day 20

- Chạy YOLO trên một clip giao lộ 20 frame để đánh giá `accept / edit / delete / missed`.
- Ghi rõ model, phiên bản và threshold vào `prelabel_report.md`.
- Chụp/ghi 3 trường hợp model bỏ sót vào `edge_cases.csv`.
- Không dùng lại pre-label chưa kiểm tra cho các clip overlap.
- Hai clip overlap vẫn phải được hai annotator gán độc lập.

## 9. Nếu muốn model xuất hiện trực tiếp trong menu AI của CVAT

CVAT Community offline thường cần triển khai model bằng serverless/Nuclio ngay trong hạ tầng CVAT. Colab không phải endpoint ổn định để CVAT gọi lâu dài. Với bài học một buổi, workflow Colab + API/import ở trên an toàn và dễ kiểm soát hơn.

Nếu cần nút `Automatic annotation` dùng trực tiếp trong CVAT, nên chạy model agent/Nuclio trên máy hoặc GPU server có địa chỉ ổn định, rồi đăng ký model theo tài liệu CVAT.
