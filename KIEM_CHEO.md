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

## Đối chiếu 8 Track gián đoạn ngày 13/12/2026

Bản ghép tại `ae77818` có 17 lượt gián đoạn trên 8 Track. Đã xem ảnh camera ở các frame 5–24 và đối chiếu quỹ đạo với LiDAR. Số điểm dưới đây đếm trong khối nội suy thử giữa hai mốc gần nhất. Điểm có thể thuộc nền hoặc vật khác.

| GID | Frame | Quan sát | Đề xuất |
|---|---|---|---|
| 1 | 8–9 | Có 11 rồi 3 điểm. Thân cây che một phần vùng người đi bộ bên phải. | Kiểm tra vị trí ở frame 8 và mức che ở frame 9. |
| 4 | 6 | Có 213 điểm ngoài các khối khác. Ảnh còn thấy nhóm người ở mép phải. | Khả năng bỏ sót cao. Đối chiếu với hai người đi sát bên trước khi thêm khối. |
| 13 | 14–15 | Có 1.103 và 1.584 điểm. Xe gần nhất ở lề trái đã khuất khỏi ảnh, vẫn còn xe khác phía trước. | Kiểm tra cả đoạn 16–18 trước khi nối lại ID 13. |
| 15 | 19 | Có 28 điểm. Người sát mép trái ở frame 18 không còn hiện rõ ở frame 19. | Kiểm tra xem ID 15 ở frame 20 có còn trong vùng camera. |
| 16 | 19 | Có 50 điểm. Không phân biệt được hai người ở mép trái. | Kiểm tra danh tính ở frame 20–21 trước khi nối. |
| 18 | 7–10 | Cả 123 điểm ở frame 7 nằm trong các khối khác. Tọa độ ngang đổi từ −8,23 m ở frame 6 sang −5,05 m ở frame 11. | Không nội suy xuyên nhóm người khi chưa xác định được danh tính. |
| 19 | 17–21 | Xe xanh đi qua hàng xe đỗ. Số điểm lần lượt là 2, 0, 0, 0 và 58. Bản ghép đặt Outside từ frame 17. | Khả năng xe đỗ bị che cao. Xem lại cờ Occluded ở frame 18–20 và thời điểm xe hiện lại ở frame 21. |
| 21 | 22 | Chỉ có 4 điểm tại vị trí ước tính của người ở xa. | Chưa đủ căn cứ xác định người bị che hay khối lệch tâm. |

### Các cặp nghi đổi ID

- **11 → 27, frame 7–8.** Xe xanh tiến liên tục về phía camera. Tâm xe dịch 0,87 m, phù hợp với chuyển động ở hai frame liền kề. Dấu hiệu này khiến quyết định tách xe ở mục 6 của sổ quyết định cần được xem lại.
- **7 → 18, frame 10–11.** Hai tâm cách nhau 0,43 m và cùng nằm gần y = −5,1 m. Đoạn cuối của ID 18 có khả năng nối tiếp ID 7.
- **2, 3, 17 và 18, frame 3–7.** Cần theo dõi riêng hai người gần y = −7,5 m và −8,2 m. Điểm cuối của ID 3 gần điểm tiếp theo của ID 2, sau đó ID 2 gần ID 17. Khoảng cách lần lượt là 0,37 m và 0,17 m.

Kết quả trên ghi nhận việc rà soát. Các đề xuất đổi ID và cờ che khuất chưa được áp dụng vào nhãn.
