# Biên bản kiểm chéo

| Nguồn | Frame 3 | Frame 7 | Frame 11 | Frame 16 | Các dòng khác | Tổng |
|---|---:|---:|---:|---:|---:|---:|
| Phase 1 | 10 | 14 | 16 | 8 | 0 | 48 |
| Phase 2 trước Job 61 | 12 | 16 | 14 | 11 | 4 | 57 |
| Phase 2 sau Job 61 | 12 | 11 | 0 | 11 | 0 | 34 |
| Phase 2 sau đồng bộ | 0 | 0 | 0 | 0 | 0 | 0 |

## Các lần đối chiếu

- **Frame 7–11, ID 7.** Ảnh camera cho thấy một người đi xe đạp. Hai khối Cyclist và Pedestrian di chuyển cùng nhau, tâm cách nhau dưới 10 cm trên mặt phẳng XY. Bản làm việc dùng một Track Cyclist bao cả người và xe, với kích thước nội suy giữa hai đầu đoạn.
- **Frame 5–7, ID 13.** Khối đơn mang số 18 cũ tại frame 7 được nối vào Track 13 theo quỹ đạo người đi bộ. Khối frame 6 được nội suy và đối chiếu với cụm điểm LiDAR. ID 18 hiện dành cho xe trước đây mang ID 23 tại frame 22–24.
- **Frame 11–12.** Bản Job 61 có 12 Track liên tục. Xe ID 19 xuất hiện từ frame 12. Hai bản ID 5 tại frame 11 trùng tâm, bản làm việc dùng kích thước từ Job 61 để giữ chiều dài gần với frame 12.

## Sau khi đồng bộ Phase 2

- **ID 1, 5 và 6.** Xe đỗ ID 1 ra khỏi ảnh sau frame 13. Hai người ở mép trái còn thấy ở frame 18. Bản làm việc kết thúc hai Track ở đây vì từ frame 19 không còn phân biệt rõ họ trong ảnh, dù LiDAR còn điểm. Cần xem lại mép ảnh nếu có góc camera khác.
- **ID 16 và 20.** Nội suy ID 16 tại frame 8–9 và ID 20 tại frame 22. Đánh dấu không chắc chắn ở cả ba frame. ID 16 tại frame 9 và ID 20 tại frame 22 có ít điểm nên được đánh dấu che khuất.
- **Hai xe đỗ.** ID 19 cũ nhảy từ x gần 31 m sang x gần 39 m. Xe ở 31 m giữ ID 19 và nối với ID 18 cũ sau khi xe xanh đi qua. Vị trí ở frame 17–21 là ước lượng, trong đó frame 17–20 có cờ che khuất. Xe ở 39 m dùng ID 18 từ frame 19.
- **Nhóm đi bộ.** ID 8, 9, 10 đi theo chiều x giảm. Đã sửa các hướng bị lật và nối ID 22 cũ ở frame 24 với ID 8. Từ frame 4, phần ID 15 cũ ở hàng y gần −7,5 m tiếp tục ID 14, còn ID 17 cũ gần −8,2 m tiếp tục ID 15. ID 21 cũ chuyển thành 17.
- **Kích thước.** Dùng một bộ kích thước cho mỗi Track, giữ cao độ đáy khi đổi chiều cao. Với người đi bộ, dùng trung vị từng chiều có giới hạn. Các tệp cá nhân lấy cùng dữ liệu tại frame chung, nên số cảnh báo ghép chỉ đo tính nhất quán sau đồng bộ.

## Đối chiếu LiDAR sau khi ghép

Đếm điểm trong từng cuboid theo tâm, góc quay và ba kích thước của khối trên 25 tệp PCD từ bộ backup. Bỏ qua các khối Outside. Trong 309 khối, 299 khối có ít nhất 10 điểm. Số điểm trong hộp có thể gồm cả nền hoặc vật khác. Các trường hợp dưới đây cần phân biệt giữa che khuất và khối lệch tâm.

| GID | Frame | Điểm trong khối theo thứ tự frame | Occluded | Kết quả đối chiếu |
|---|---|---|---|---|
| 9 | 4 | 8 | Tắt | Nới tạm 5 cm mỗi mặt để kiểm tra thì đếm được 23 điểm. Cần xem lại biên khối trên CVAT. |
| 16 | 4 | 3 | Tắt | Frame 3 và 5 có 82 và 68 điểm. Nới 5 cm vẫn chỉ có 3 điểm ở frame 4. |
| 16 | 9 | 3 | Bật | Frame 8 có 11 điểm, frame 10 có 107. Frame 9 đã đánh dấu không chắc chắn. |
| 19 | 17–20 | 2, 0, 0, 0 | Bật | Ảnh có xe xanh đi qua che hàng xe đỗ. Frame 16 và 21 có 37 và 57 điểm. Track giữ cùng ID qua đoạn che. |
| 17 | 19 | 3 | Tắt | Nới 5 cm vẫn có 3 điểm. Cần so với ID 20 gần đó. |
| 20 | 22 | 4 | Bật | Đã đánh dấu không chắc chắn. |
| 20 | 24 | 8 | Tắt | Nới 5 cm có 9 điểm. Kiểm tra lại người ở xa phía bên phải tại cuối chuỗi. |

Việc nới khối chỉ dùng khi đếm thử. Tọa độ trong JSON giữ nguyên. ID 1 có Outside tại frame 14, ID 5 và 6 có Outside tại frame 19. Ảnh ở mép trái không đủ để xác minh độc lập danh tính từng người sau frame 18.

## Đối chiếu từng cảnh báo

Tên người kiểm theo phân công. Tọa độ tâm tính bằng mét. Một vật có thể tạo nhiều cảnh báo. Kết quả kiểm tra tự động chưa thay thế xác nhận của từng thành viên.

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| P1 | Phát → Hiện | 3 | Pedestrian (34.9, -3.8) | kích thước lệch quá 15% | Chưa xác minh |
| P1 | Phát → Hiện | 3 | Pedestrian (34.9, -3.8) | hướng lệch quá 15 độ | Chưa xác minh |
| P1 | Phát → Hiện | 3 | Pedestrian (21.6, 8.1) | kích thước lệch quá 15% | Chưa xác minh |
| P1 | Phát → Hiện | 3 | Pedestrian (21.6, 8.7) | kích thước lệch quá 15% | Chưa xác minh |
| P1 | Phát → Hiện | 3 | Pedestrian (20.4, -9.2) | kích thước lệch quá 15% | Chưa xác minh |
| P1 | Phát → Hiện | 3 | Pedestrian (35.1, -4.7) | kích thước lệch quá 15% | Chưa xác minh |
| P1 | Phát → Hiện | 3 | Pedestrian (35.1, -4.7) | hướng lệch quá 15 độ | Chưa xác minh |
| P1 | Phát → Hiện | 3 | Van (28.0, 0.3) | kích thước lệch quá 15% | Chưa xác minh |
| P1 | Phát → Hiện | 3 | Pedestrian (35.2, -5.2) | kích thước lệch quá 15% | Chưa xác minh |
| P1 | Phát → Hiện | 3 | Pedestrian (35.2, -5.2) | hướng lệch quá 15 độ | Chưa xác minh |
| P1 | Hiện → Huy | 7 | Pedestrian (21.6, -9.3) | Chỉ có trong bản của Hiện | Chưa xác minh |
| P1 | Hiện → Huy | 7 | Pedestrian (14.2, -7.5) | Chỉ có trong bản của Hiện | Chưa xác minh |
| P1 | Hiện → Huy | 7 | Cyclist (22.4, 4.1) | Chỉ có trong bản của Huy | Chưa xác minh |
| P1 | Hiện → Huy | 7 | Pedestrian (22.7, 8.0) | kích thước lệch quá 15% | Chưa xác minh |
| P1 | Hiện → Huy | 7 | Pedestrian (33.7, -3.8) | kích thước lệch quá 15% | Chưa xác minh |
| P1 | Hiện → Huy | 7 | Pedestrian (33.7, -3.8) | hướng lệch quá 15 độ | Chưa xác minh |
| P1 | Hiện → Huy | 7 | Pedestrian (14.4, -5.1) | kích thước lệch quá 15% | Chưa xác minh |
| P1 | Hiện → Huy | 7 | Pedestrian (34.0, -4.6) | hướng lệch quá 15 độ | Chưa xác minh |
| P1 | Hiện → Huy | 7 | Cyclist (22.4, 4.1) | khác lớp: Cyclist / Pedestrian | Chưa xác minh |
| P1 | Hiện → Huy | 7 | Cyclist (22.4, 4.1) | kích thước lệch quá 15% | Chưa xác minh |
| P1 | Hiện → Huy | 7 | Pedestrian (14.1, -6.1) | kích thước lệch quá 15% | Chưa xác minh |
| P1 | Hiện → Huy | 7 | Pedestrian (33.8, -5.2) | kích thước lệch quá 15% | Chưa xác minh |
| P1 | Hiện → Huy | 7 | Pedestrian (33.8, -5.2) | hướng lệch quá 15 độ | Chưa xác minh |
| P1 | Hiện → Huy | 7 | Pedestrian (14.1, -7.0) | kích thước lệch quá 15% | Chưa xác minh |
| P1 | Huy → Tùng | 11 | Pedestrian (18.3, 4.0) | Chỉ có trong bản của Huy | Chưa xác minh |
| P1 | Huy → Tùng | 11 | Pedestrian (15.5, -6.0) | Chỉ có trong bản của Tùng | Chưa xác minh |
| P1 | Huy → Tùng | 11 | Pedestrian (15.5, -7.5) | Chỉ có trong bản của Tùng | Chưa xác minh |
| P1 | Huy → Tùng | 11 | Pedestrian (14.9, -8.4) | Chỉ có trong bản của Tùng | Chưa xác minh |
| P1 | Huy → Tùng | 11 | Car (31.6, 6.4) | Chỉ có trong bản của Tùng | Chưa xác minh |
| P1 | Huy → Tùng | 11 | Pedestrian (15.5, -6.6) | Chỉ có trong bản của Tùng | Chưa xác minh |
| P1 | Huy → Tùng | 11 | Pedestrian (32.3, -3.8) | kích thước lệch quá 15% | Chưa xác minh |
| P1 | Huy → Tùng | 11 | Pedestrian (32.3, -3.8) | hướng lệch quá 15 độ | Chưa xác minh |
| P1 | Huy → Tùng | 11 | Pedestrian (23.7, 8.0) | kích thước lệch quá 15% | Chưa xác minh |
| P1 | Huy → Tùng | 11 | Pedestrian (32.7, -4.5) | kích thước lệch quá 15% | Chưa xác minh |
| P1 | Huy → Tùng | 11 | Pedestrian (32.7, -4.5) | hướng lệch quá 15 độ | Chưa xác minh |
| P1 | Huy → Tùng | 11 | Pedestrian (15.8, -5.0) | kích thước lệch quá 15% | Chưa xác minh |
| P1 | Huy → Tùng | 11 | Cyclist (18.3, 4.0) | kích thước lệch quá 15% | Chưa xác minh |
| P1 | Huy → Tùng | 11 | Pedestrian (32.5, -5.2) | kích thước lệch quá 15% | Chưa xác minh |
| P1 | Huy → Tùng | 11 | Pedestrian (32.5, -5.2) | hướng lệch quá 15 độ | Chưa xác minh |
| P1 | Huy → Tùng | 11 | Pedestrian (22.5, -9.1) | kích thước lệch quá 15% | Chưa xác minh |
| P1 | Tùng → Vũ | 16 | Car (31.2, 7.1) | Chỉ có trong bản của Tùng | Chưa xác minh |
| P1 | Tùng → Vũ | 16 | Pedestrian (49.7, -5.7) | Chỉ có trong bản của Tùng | Chưa xác minh |
| P1 | Tùng → Vũ | 16 | Pedestrian (49.8, -6.5) | Chỉ có trong bản của Tùng | Chưa xác minh |
| P1 | Tùng → Vũ | 16 | Pedestrian (23.6, -8.6) | Chỉ có trong bản của Tùng | Chưa xác minh |
| P1 | Tùng → Vũ | 16 | Car (15.4, 6.5) | Chỉ có trong bản của Vũ | Chưa xác minh |
| P1 | Tùng → Vũ | 16 | Pedestrian (30.4, -3.3) | kích thước lệch quá 15% | Chưa xác minh |
| P1 | Tùng → Vũ | 16 | Van (39.2, 0.5) | kích thước lệch quá 15% | Chưa xác minh |
| P1 | Tùng → Vũ | 16 | Car (23.4, 6.4) | kích thước lệch quá 15% | Chưa xác minh |
| P2 | Phát → Hiện | 3 | Pedestrian (34.9, -3.8) · ID 8 | kích thước lệch quá 15% | Đã đồng bộ, ghép lại không còn báo |
| P2 | Phát → Hiện | 3 | Pedestrian (34.9, -3.8) · ID 8 | hướng lệch quá 15 độ | Đã đồng bộ, ghép lại không còn báo |
| P2 | Phát → Hiện | 3 | Pedestrian (21.6, 8.1) · ID 6 | kích thước lệch quá 15% | Đã đồng bộ, ghép lại không còn báo |
| P2 | Phát → Hiện | 3 | Pedestrian (21.6, 8.7) · ID 5 | kích thước lệch quá 15% | Đã đồng bộ, ghép lại không còn báo |
| P2 | Phát → Hiện | 3 | Cyclist (26.7, 4.2) · ID 7 | kích thước lệch quá 15% | Đã đồng bộ, ghép lại không còn báo |
| P2 | Phát → Hiện | 3 | Pedestrian (20.4, -9.2) · ID 16 | kích thước lệch quá 15% | Đã đồng bộ, ghép lại không còn báo |
| P2 | Phát → Hiện | 3 | Pedestrian (35.1, -4.7) · ID 9 | kích thước lệch quá 15% | Đã đồng bộ, ghép lại không còn báo |
| P2 | Phát → Hiện | 3 | Pedestrian (35.1, -4.7) · ID 9 | hướng lệch quá 15 độ | Đã đồng bộ, ghép lại không còn báo |
| P2 | Phát → Hiện | 3 | Pedestrian (12.8, -6.9) · ID 13 | kích thước lệch quá 15% | Đã đồng bộ, ghép lại không còn báo |
| P2 | Phát → Hiện | 3 | Van (28.0, 0.3) · ID 3 | kích thước lệch quá 15% | Đã đồng bộ, ghép lại không còn báo |
| P2 | Phát → Hiện | 3 | Pedestrian (35.2, -5.2) · ID 10 | kích thước lệch quá 15% | Đã đồng bộ, ghép lại không còn báo |
| P2 | Phát → Hiện | 3 | Pedestrian (35.2, -5.2) · ID 10 | hướng lệch quá 15 độ | Đã đồng bộ, ghép lại không còn báo |
| P2 | Hiện → Huy | 7 | Pedestrian (14.2, -7.5) · ID 15 | chỉ người 2 gán | Đã đồng bộ, ghép lại không còn báo |
| P2 | Hiện → Huy | 7 | Pedestrian (21.6, -9.3) · ID 16 | chỉ người 2 gán | Đã đồng bộ, ghép lại không còn báo |
| P2 | Hiện → Huy | 7 | Pedestrian (22.7, 8.0) · ID 6 | kích thước lệch quá 15% | Đã đồng bộ, ghép lại không còn báo |
| P2 | Hiện → Huy | 7 | Pedestrian (33.7, -3.8) · ID 8 | kích thước lệch quá 15% | Đã đồng bộ, ghép lại không còn báo |
| P2 | Hiện → Huy | 7 | Pedestrian (33.7, -3.8) · ID 8 | hướng lệch quá 15 độ | Đã đồng bộ, ghép lại không còn báo |
| P2 | Hiện → Huy | 7 | Pedestrian (14.4, -5.1) · ID 11 | kích thước lệch quá 15% | Đã đồng bộ, ghép lại không còn báo |
| P2 | Hiện → Huy | 7 | Pedestrian (34.0, -4.6) · ID 9 | hướng lệch quá 15 độ | Đã đồng bộ, ghép lại không còn báo |
| P2 | Hiện → Huy | 7 | Pedestrian (22.6, 8.7) · ID 5 | kích thước lệch quá 15% | Đã đồng bộ, ghép lại không còn báo |
| P2 | Hiện → Huy | 7 | Pedestrian (14.1, -6.1) · ID 12 | kích thước lệch quá 15% | Đã đồng bộ, ghép lại không còn báo |
| P2 | Hiện → Huy | 7 | Pedestrian (33.8, -5.2) · ID 10 | kích thước lệch quá 15% | Đã đồng bộ, ghép lại không còn báo |
| P2 | Hiện → Huy | 7 | Pedestrian (33.8, -5.2) · ID 10 | hướng lệch quá 15 độ | Đã đồng bộ, ghép lại không còn báo |
| P2 | Tùng → Vũ | 16 | Pedestrian (49.7, -5.7) · ID 21 | chỉ người 4 gán | Đã đồng bộ, ghép lại không còn báo |
| P2 | Tùng → Vũ | 16 | Pedestrian (49.8, -6.5) · ID 20 | chỉ người 4 gán | Đã đồng bộ, ghép lại không còn báo |
| P2 | Tùng → Vũ | 16 | Pedestrian (23.6, -8.6) · ID 16 | chỉ người 4 gán | Đã đồng bộ, ghép lại không còn báo |
| P2 | Tùng → Vũ | 16 | Car (31.2, 7.1) · ID 19 | chỉ người 4 gán | Đã đồng bộ, ghép lại không còn báo |
| P2 | Tùng → Vũ | 16 | Car (15.4, 6.5) · ID 1 | chỉ người 5 gán | Đã đồng bộ, ghép lại không còn báo |
| P2 | Tùng → Vũ | 16 | Pedestrian (24.6, 9.0) · ID 5 | kích thước lệch quá 15% | Đã đồng bộ, ghép lại không còn báo |
| P2 | Tùng → Vũ | 16 | Pedestrian (30.4, -3.3) · ID 8 | kích thước lệch quá 15% | Đã đồng bộ, ghép lại không còn báo |
| P2 | Tùng → Vũ | 16 | Pedestrian (30.6, -4.1) · ID 9 | kích thước lệch quá 15% | Đã đồng bộ, ghép lại không còn báo |
| P2 | Tùng → Vũ | 16 | Pedestrian (24.4, 8.5) · ID 6 | kích thước lệch quá 15% | Đã đồng bộ, ghép lại không còn báo |
| P2 | Tùng → Vũ | 16 | Van (39.2, 0.5) · ID 3 | kích thước lệch quá 15% | Đã đồng bộ, ghép lại không còn báo |
| P2 | Tùng → Vũ | 16 | Car (23.4, 6.4) · ID 2 | kích thước lệch quá 15% | Đã đồng bộ, ghép lại không còn báo |
