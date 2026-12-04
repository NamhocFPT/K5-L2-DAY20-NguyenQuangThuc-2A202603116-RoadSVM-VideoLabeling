# Nhãn dữ liệu

Thư mục này lưu các file nhãn xuất từ CVAT, được tổ chức theo vòng làm việc và thành viên phụ trách.

```text
Data/Label/
├── Round1/
│   ├── hoanganh/
│   ├── nam/
│   ├── thang/
│   └── thuc/
└── Round2/
    ├── hoanganh/
    ├── nam/
    ├── thang/
    └── thuc/
```

## Quy ước

- `Round1/`: nhãn do từng annotator thực hiện độc lập trước bước đồng thuận.
- `Round2/`: nhãn sau khi cập nhật guideline và kiểm tra chất lượng.
- Tên thư mục thành viên dùng chữ thường, không dấu:
  - `hoanganh`: Đỗ Hoàng Anh
  - `nam`: Nguyễn Hoài Nam
  - `thang`: Nguyễn Quốc Thắng
  - `thuc`: Nguyễn Quang Thức
- File nhãn dùng định dạng **CVAT for video 1.1** (`.xml`).
- Tên file nên theo mẫu:

```text
<ma_nhom>_<clip>_<nguoi_phu_trach>.xml
```

Ví dụ: `2A202603116_v05_dohoanganh.xml`.

Các clip overlap `v05` và `v06` được annotator thực hiện riêng trên từng task CVAT. Không sửa hoặc xoá nhãn của thành viên khác; nếu cần cập nhật, lưu phiên bản ở đúng vòng làm việc tương ứng.
