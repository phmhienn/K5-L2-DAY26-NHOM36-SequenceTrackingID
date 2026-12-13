# Biên bản kiểm chéo

| Phase | Người kiểm ↔ chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---:|---|---|---|
| 1 | Phát ↔ Hiện | 3 | 8 pedestrian/van khác | Kích thước và hướng lệch quá 15% (9 dòng trong `khac_biet_p1.csv`) | Chưa chỉnh hình học trên CVAT |
| 1 | Hiện ↔ Huy | 7 | Cyclist (22.4, 4.1) | Khác lớp Cyclist/Pedestrian; 2 vật “chỉ người 2 gán” | Đã chốt lớp Cyclist (gid 12); thiếu hình học |
| 1 | Huy ↔ Tùng | 11 | 10 pedestrian/car | “Chỉ người 3 gán” và kích thước/hướng lệch (15 dòng) | Chưa bổ sung trên CVAT |
| 1 | Tùng ↔ Vũ | 16 | Car, Pedestrian | “Chỉ người 4/5 gán”, kích thước Van lệch (10 dòng) | Chưa bổ sung trên CVAT |
| 2 | Phát ↔ Hiện | 3 | gid 9, 15, 16, 1, 8, 4, 10, 6 | Kích thước/hướng lệch quá 15% (12 dòng trong `khac_biet_p2.csv`) | Chưa chỉnh hình học trên CVAT |
| 2 | Hiện ↔ Huy | 4–6 | gid 2 (12.7–13.5, -8.2) và (13.8, -7.5) | Một gid cho hai khối ở cấp trùng số | Đã sửa: tách gid 17, 18 trong `nop_bai/p2/2.json` |
| 2 | Hiện ↔ Huy | 7 | Cyclist gid 12 / Pedestrian (22.4, 4.1) | Khác lớp Cyclist/Pedestrian | Đã sửa: xóa Track Pedestrian của người 3, giữ Cyclist |
| 2 | Huy ↔ Tùng | 9–24 | Cyclist (26.8, 4.2) | gid 17 vừa là pedestrian vừa là Cyclist ở vùng lặp | Đã sửa: cấp gid 23 cho cyclist theo `SO_ID.csv` |
| 2 | Tùng ↔ Vũ | 16 | gid 20, 21, 1, 19, 13 | “Chỉ một người gán” (5 dòng) và kích thước lệch | Chưa bổ sung trên CVAT |
| 2 | Phát ↔ cả nhóm | 7–23 | gid 27 Car (34.7, 3.5) | Cần tách khỏi chuỗi xe gid 11; đối chiếu `nop_bai/p1/nhom.json` xác nhận 2 xe khác nhau | Đã sửa: cấp gid 27 riêng, ghép được Track 7–23 |
