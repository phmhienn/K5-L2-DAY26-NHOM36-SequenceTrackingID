# Sổ quyết định

## Quy ước đã có trong tài liệu nhóm

Các quy ước dưới đây lấy từ [phân công](TEAM.md), [hướng dẫn gán nhãn](GUIDELINE.md) và [cách phối hợp](PHOI_HOP.md). Nhóm phân công Hiện giữ sổ. Chưa có biên bản buổi hiệu chỉnh frame 0 và 12 để xác nhận ai đã chốt từng trường hợp.

| # | Frame, vật | Câu hỏi | Quy ước áp dụng | Nguồn |
|---|---|---|---|---|
| 1 | 0 và 12 | Vật nào thuộc phạm vi gán? | Vật nhìn thấy trên ảnh camera, cách xe ghi hình tối đa 40 m và có ít nhất 10 điểm LiDAR. | GUIDELINE mục 1 |
| 2 | 3, 7, 11 và 16 | Khi nào cần kiểm tra lại hình học? | So từng cặp khối, kiểm tra lại khi kích thước lệch trên 15% hoặc hướng lệch trên 15°. | PHOI_HOP mục 4 |
| 3 | Người và xe đạp | Phân biệt hai lớp thế nào? | Người dắt xe thuộc lớp Pedestrian. Người ngồi trên xe thuộc lớp Cyclist, một khối bao cả người và xe. | GUIDELINE mục 1 |
| 4 | Vật xuất hiện ở hai khúc | Bàn giao ID thế nào? | Người nhận khúc đối chiếu vật ở frame chung và giữ ID đã cấp trước khi cấp số mới. | TEAM, mục bàn giao |

## Các việc chưa có kết luận

- **Frame 0 và 12.** Chưa có số đếm độc lập và ý kiến của từng thành viên trong buổi hiệu chỉnh. Không dùng số cảnh báo tại các frame giao nhau để thay cho số liệu này.

### Đối chiếu lại hai frame trên bản ghép Phase 2

| Frame | Car | Van | Cyclist | Pedestrian | Tổng | Ít điểm nhất trong một khối |
|---|---:|---:|---:|---:|---:|---:|
| 0 | 3 | 1 | 1 | 11 | 16 | 20 (ID 9) |
| 12 | 4 | 1 | 1 | 7 | 13 | 56 (ID 10) |

Số đếm lấy từ các khối có `outside=false` trong `nop_bai/p2/nhom.json`, sau khi đồng bộ. Cả 29 khối đều có ít nhất 10 điểm bên trong. Để xác nhận buổi hiệu chỉnh ban đầu, cần đối chiếu số đếm riêng của từng người và quyết định khi có khác biệt.

### Nguồn ID

Bản gốc của Phát, Hiện, Huy, Tùng và Vũ lần lượt có 16, 38, 19, 15 và 26 mục trống GID. Năm bản làm việc có đủ GID cho 75 mục. Cột `nguoi_cap` trong [sổ ID](SO_ID.csv) ghi nguồn tự động. Chưa có căn cứ để ghi tên người cấp. Theo frame xuất hiện đầu tiên, có thể tra lại việc bàn giao như sau.

| GID | Frame đầu | Người phụ trách frame cần đối chiếu |
|---|---:|---|
| 1–16 | 0 | Phát |
| 19 | 12 | Tùng |
| 17, 20 | 16 | Tùng và Vũ |
| 18 | 19 | Vũ |

## Xử lý trên bản làm việc sau Job 61

- **Frame 7–11, ID 7.** Ảnh camera cho thấy một người đi xe đạp. Hai khối Cyclist và Pedestrian di chuyển cùng nhau, tâm cách nhau dưới 10 cm trên mặt phẳng XY. Bản làm việc dùng một Track Cyclist bao cả người và xe, với kích thước nội suy giữa hai đầu đoạn.
- **Frame 5–7, ID 13.** Khối đơn mang số 18 cũ tại frame 7 được nối vào Track 13 theo quỹ đạo người đi bộ. Khối frame 6 được nội suy và đối chiếu với cụm điểm LiDAR. Ở bước này, ID 18 được dành cho xe trước đây mang ID 23 tại frame 22–24.
- **Frame 11–12.** Bản Job 61 có 12 Track liên tục. Xe ID 19 xuất hiện từ frame 12. Hai bản ID 5 tại frame 11 trùng tâm, bản làm việc dùng kích thước từ Job 61 để giữ chiều dài gần với frame 12.

## Điều chỉnh tiếp theo trong bản Phase 2

- **ID 1, 5 và 6.** Xe đỗ ID 1 ra khỏi ảnh sau frame 13. Hai người ở mép trái còn thấy ở frame 18. Bản làm việc kết thúc hai Track ở đây vì từ frame 19 không còn phân biệt rõ họ trong ảnh, dù LiDAR còn điểm. Cần xem lại mép ảnh nếu có góc camera khác.
- **ID 16 và 20.** Nội suy ID 16 tại frame 8–9 và ID 20 tại frame 22. Đánh dấu không chắc chắn ở cả ba frame. ID 16 tại frame 9 và ID 20 tại frame 22 có ít điểm nên được đánh dấu che khuất.
- **Hai xe đỗ.** ID 19 cũ nhảy từ x gần 31 m sang x gần 39 m. Xe ở 31 m giữ ID 19 và nối với ID 18 cũ sau khi xe xanh đi qua. Vị trí ở frame 17–21 là ước lượng, trong đó frame 17–20 có cờ che khuất. Xe ở 39 m dùng ID 18 từ frame 19.
- **Nhóm đi bộ.** ID 8, 9, 10 đi theo chiều x giảm. Đã sửa các hướng bị lật và nối ID 22 cũ ở frame 24 với ID 8. Từ frame 4, phần ID 15 cũ ở hàng y gần −7,5 m tiếp tục ID 14, còn ID 17 cũ gần −8,2 m tiếp tục ID 15. ID 21 cũ chuyển thành 17.
- **Kích thước.** Dùng một bộ kích thước cho mỗi Track, giữ cao độ đáy khi đổi chiều cao. Với người đi bộ, dùng trung vị từng chiều có giới hạn. Các tệp cá nhân lấy cùng dữ liệu tại frame chung, nên số cảnh báo ghép chỉ đo tính nhất quán sau đồng bộ.
