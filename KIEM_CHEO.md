# Biên bản kiểm chéo

| Phase | Người kiểm ↔ chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---:|---|---|---|
| 1 | Phát ↔ Hiện | 3 | 8 pedestrian/van khác | Kích thước và hướng lệch quá 15% (9 dòng trong `khac_biet_p1.csv`) | Đã đồng bộ JSON tại frame 3. Chưa cập nhật CVAT |
| 1 | Hiện ↔ Huy | 7 | Cyclist (22.4, 4.1) | Khác lớp Cyclist/Pedestrian; 2 vật “chỉ người 2 gán” | Đã chốt lớp Cyclist (gid 12); thiếu hình học |
| 1 | Huy ↔ Tùng | 11 | 10 pedestrian/car | “Chỉ người 3 gán” và kích thước/hướng lệch (15 dòng) | Đã đồng bộ JSON tại frame 16. Chưa cập nhật CVAT |
| 1 | Tùng ↔ Vũ | 16 | Car, Pedestrian | “Chỉ người 4/5 gán”, kích thước Van lệch (10 dòng) | Đã đồng bộ JSON tại frame 16. Chưa cập nhật CVAT |
| 2 | Phát ↔ Hiện | 3 | gid 9, 15, 16, 1, 8, 4, 10, 6 | Kích thước/hướng lệch quá 15% (12 dòng trong `khac_biet_p2.csv`) | Đã đồng bộ JSON tại frame 3. Chưa cập nhật CVAT |
| 2 | Hiện ↔ Huy | 4–6 | gid 2 (12.7–13.5, -8.2) và (13.8, -7.5) | Một gid cho hai khối ở cấp trùng số | Đã sửa: tách gid 17, 18 trong `nop_bai/p2/2.json` |
| 2 | Hiện ↔ Huy | 7 | Cyclist gid 12 / Pedestrian (22.4, 4.1) | Khác lớp Cyclist/Pedestrian | Đã sửa: xóa Track Pedestrian của người 3, giữ Cyclist |
| 2 | Huy ↔ Tùng | 9–24 | Cyclist (26.8, 4.2) | gid 17 vừa là pedestrian vừa là Cyclist ở vùng lặp | Đã sửa: cấp gid 23 cho cyclist theo `SO_ID.csv` |
| 2 | Tùng ↔ Vũ | 16 | gid 20, 21, 1, 19, 13 | “Chỉ một người gán” (5 dòng) và kích thước lệch | Đã đồng bộ JSON tại frame 16. Chưa cập nhật CVAT |
| 2 | Phát ↔ cả nhóm | 7–23 | gid 27 Car (34.7, 3.5) | Cần tách khỏi chuỗi xe gid 11; đối chiếu `nop_bai/p1/nhom.json` xác nhận 2 xe khác nhau | Đã sửa: cấp gid 27 riêng, bản ghép hiện có Track 8–22 |

## Phase 2 sau khi bổ sung frame 11

| Frame | Kích thước | Hướng | Một bên gán | Khác GID | Còn lại sau ghép |
|---|---:|---:|---:|---:|---:|
| 3 | 9 | 3 | 0 | 0 | 0 |
| 7 | 8 | 3 | 2 | 1 | 0 |
| 11 | 2 | 0 | 0 | 0 | 0 |
| 16 | 6 | 0 | 5 | 0 | 0 |

- Frame 3 và 7. Đối chiếu hai bản tại từng vị trí. GID 6, 8, 9 đi theo chiều x giảm nên các hướng ngược ở đoạn 3–7 được xoay 180°. Frame 7 bổ sung ID 1 và 17 ở tệp 3. Hai bản dùng ID 11 tại frame 7.
- Frame 11. Giữ kích thước ID 12 và 16 theo Job 61. Khối Cyclist chứa 334 điểm so với 167 điểm ở bản kia. Hai khối Pedestrian chứa lần lượt 51 và 49 điểm.
- Frame 16. Bổ sung ID 13 từ tệp 5 sang tệp 4, ID 1, 19, 20 và 21 từ tệp 4 sang tệp 5. Cần kiểm tra lại ID 13 ở mép ảnh vì nhiều điểm LiDAR chưa đủ để xác nhận xe còn trong ảnh.
- Các bên đã dùng chung khối tại vị trí bất đồng. Kết quả 0 dòng phản ánh sự nhất quán của JSON. Các thay đổi này chưa được nhập vào CVAT.
