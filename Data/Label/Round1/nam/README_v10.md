# v10 – ghi chú gán nhãn

File `2A202603186_v10_nguyenhoainam.xml` do **Nguyễn Quốc Thắng** gán hỗ trợ Nguyễn Hoài Nam (clip riêng của Nam theo TEAM.md). Nam kiểm lại trong CVAT trước khi nộp.

**Cách làm:** pre-label ghép 4 model (Mask2Former, SegFormer, YOLOP, YOLO11x), sau đó sửa tay. Chỉ giữ 5 lớp của guideline v0. Tự kiểm QCV-21…24: 0 lỗi.

| Clip | Track pre-label (5 lớp) | Giữ | Sửa | Xoá | Bỏ sót (vẽ thêm) | Track nộp |
| --- | --- | --- | --- | --- | --- | --- |
| v10 | 18 | 2 | 8 | 8 | 1 | 11 |

| Track | Sửa gì | Lý do |
| --- | --- | --- |
| traffic_sign ×4 (giàn biển chỉ dẫn) | Tách 2 box gom cụm thành 4 biển (Newport, Baltimore, Wilmington, Port of Wilm), cắt ở frame biển ra khỏi mép trên (f13–15) | Box gom cụm; box còn treo lại sau khi biển đã ra khỏi hình (f16–18) |
| traffic_sign ×5 | Xoá | Nằm trên logo khiên "295" in đè ở góc dưới trái (lỗi dữ liệu loại D) |
| traffic_sign ×1, traffic_light ×2 | Xoá | Biển tiêu hình thoi đỏ ~10 px ở mũi tách nhánh; clip không có đèn giao thông |
| lane (vạch đứt giữa đường chính) | Nối track 3 + 4 | Tách ID |
| lane (vạch mép phải lối ra) | Nối track 2 + 5, thêm f18–19 | Tách ID; mất 2 frame cuối |
| lane (vạch trái lối ra) | Tách: dashed f0–4, solid f5–19; thêm f15–19 | Vạch đứt của làn ra chuyển thành vạch liền mũi tách nhánh (style bất biến) |
| lane (vạch mép phải đường chính) | **Vẽ thêm** f13–19 | Model bỏ sót |

Chưa gán (theo guideline v0): chữ "I-295 – New Castle County, DE" và logo khiên 295 in đè; biển nhỏ ở xa < 12 px.
