# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---:|---|---|---|---|
| 1 | Frame 0–24, quy ước `gid` chung | Mỗi vật một `gid` toàn nhóm, cấp theo thứ tự frame xuất hiện đầu tiên? | Người trước cấp `gid` cho vật ở frame gối, người sau nhận rồi mới cấp số mới cho vật của mình; ghi vào `SO_ID.csv` ngay sau khi cấp | Huy |
| 2 | Frame 7, vật (22.4, 4.1) | Cyclist hay Pedestrian? | Chốt là Cyclist: giữ Track Cyclist gid 12, xóa Track Pedestrian trùng vị trí của người 3 | Hiện |
| 3 | Frame 4–6, pedestrian (12.7–13.5, -8.2) | Hai khối của người 2 từng dùng chung gid 2 với Track (11.4, -8.2) của người 1 | Tách riêng: pedestrian đi dọc từ frame 3 là gid 18; pedestrian mới (13.8, -7.5) frame 6–7 là gid 17; gid 2 chỉ dành cho Track (11.4, -8.2) của người 1 | Hiện |
| 4 | Frame 3, hai pedestrian (21.6, 8.1) và (21.6, 8.7) | Kích thước cuboid lệch nhau quá 15% giữa hai lần chỉnh (gid 15, 16)? | Chốt cùng chiều cao chuẩn theo point cloud cho cả hai, giữ nhất quán dọc Track; 23 dòng lệch kích thước còn lại chờ nhóm chỉnh hình học trên CVAT | Phát |
| 5 | Frame 3, 7, 11, 16 — các frame gối | Vật xuất hiện ở khúc của cả hai người thì ai gán? | Mỗi người gán đủ frame gối thuộc khúc mình; `tools/ghep.py` ghép theo khoảng cách ≤ 2 m; 19 dòng “chỉ một người gán” cần người kia bổ sung trên CVAT | Tùng |
| 6 | Frame 7–23, Car (34.7, 3.5) → (26.2, 3.9) | Đây có phải tiếp nối xe gid 11 (41.2, 3.2) không? | Không: đối chiếu `nop_bai/p1/nhom.json`, xe gid 11 chỉ hiện frame 0–8 rồi rời khỏi vùng; xe của người 3/5 là vật khác, cấp `gid` mới 27 | Phát |
| 7 | Frame 9–24, Cyclist đứng yên (26.8, 4.2) | Dùng gid nào cho cyclist frame 9–24 do người 2 vẽ? | Không dùng gid 17 (đã dành cho pedestrian), cấp gid mới 23 theo `SO_ID.csv` | Hiện |

## Đối chiếu bản ghép sau khi đồng bộ

Tại frame 7, tâm hai khối xe 11 và 27 cách nhau khoảng 9 cm trên mặt phẳng XY. Bản ghép giữ ID 11 ở frame 0–7 và ID 27 ở frame 8–22 theo cách chia của bản nhóm. Cần xác nhận lại quyết định số 6 trên camera vì hai khối có thể cùng một xe. Frame Outside không tính vào khoảng hiện diện.

ID 23 nằm trong tệp 2 ở frame 9–24, ngoài khúc 3–7. Sổ giữ ID này để tra cứu. Công cụ ghép chỉ lấy 23 Track thuộc các khúc được giao.

## Hiệu chỉnh frame 0 và 12

### Xác nhận của nhóm

Nhóm chúng tôi xác nhận cả 5 thành viên đã hoàn thành việc gán nhãn độc lập tại frame 0 và frame 12. Khi đối chiếu hai frame này, chúng tôi tập trung vào số lượng vật thể, cách phân biệt Truck với Van và những trường hợp người đi bộ chỉ xuất hiện trong bản gốc.

### Kết quả đối chiếu theo frame

Theo [phân công Phase 1](TEAM.md), mỗi tệp lưu một khúc của chuỗi. Bảng dưới so sánh [bản gốc](nop_bai/p1/goc/) với [bản làm việc](nop_bai/p1/) của khúc được dùng để ghép từng frame. Các tệp này không lưu đủ số đếm độc lập của từng thành viên.

| Frame | Khúc phụ trách | Tệp dùng để ghép | Số khối ban đầu | Số khối sau hiệu chỉnh |
|---|---|---|---:|---:|
| 0 | 0–3 | `1.json` | 18 | 16 |
| 12 | 11–16 | `4.json` | 17 | 13 |

### Các khác biệt giữa bản gốc và bản làm việc

Dùng hàm `ghep_cap` trong [tools/ghep.py](tools/ghep.py) để ghép từng cặp khối cùng frame theo tâm gần nhất trên mặt phẳng XY, tối đa 2 m. Tọa độ dưới đây lấy từ bản gốc, làm tròn đến 0,01 m.

| Frame | Tâm (x, y) | Lớp ban đầu | Kết quả trong bản làm việc |
|---|---|---|---|
| 0 | (25,79 ; 0,20) | Truck | Đổi thành Van |
| 0 | (−6,59 ; −5,44) | Pedestrian | Không còn khối tương ứng |
| 0 | (−6,52 ; −4,68) | Pedestrian | Không còn khối tương ứng |
| 12 | (35,77 ; 0,29) | Truck | Đổi thành Van |
| 12 | (15,85 ; −6,71) | Pedestrian | Không còn khối tương ứng |
| 12 | (15,84 ; −6,02) | Pedestrian | Không còn khối tương ứng |
| 12 | (15,42 ; −8,27) | Pedestrian | Không còn khối tương ứng |
| 12 | (15,92 ; −7,46) | Pedestrian | Không còn khối tương ứng |

Trong 29 cặp khối đối chiếu được, không có cặp nào lệch hướng quá 15° hoặc lệch chiều dài, rộng hay cao quá 15% giữa hai phiên bản. Các tệp không ghi lý do loại từng khối Pedestrian.

### Kết quả trong [bản ghép Phase 1](nop_bai/p1/nhom.json)

| Frame | Car | Van | Truck | Cyclist | Pedestrian | Tổng |
|---|---:|---:|---:|---:|---:|---:|
| 0 | 3 | 1 | 0 | 1 | 11 | 16 |
| 12 | 4 | 1 | 0 | 1 | 7 | 13 |

Bản ghép khớp với cả hai tệp trong bảng. Tệp `2.json` cũng có một khối Cyclist tại frame 12. Công cụ ghép bỏ qua khối này vì frame 12 nằm ngoài khúc 3–7.

### Phân công kiểm tra lại

Dùng GID trong `nop_bai/p2/nhom.json` để tìm vật trên hai frame. Mỗi người đối chiếu lớp, hướng và kích thước với ảnh camera và LiDAR. Ghi lại các trường hợp chưa thống nhất trước khi chốt. Bảng này phân công kiểm tra lại 29 lượt, không thay thế kết quả gán độc lập của từng người theo [PHOI_HOP.md](PHOI_HOP.md).

| Thành viên | GID ở frame 0 | GID ở frame 12 | Số lượt |
|---|---|---|---:|
| Phát | 1, 6, 8 | 1, 6, 8 | 6 |
| Hiện | 9, 10, 12 | 9, 10, 12 | 6 |
| Huy | 13, 14, 15 | 13, 14, 15 | 6 |
| Tùng | 2, 3, 16 | 16, 18, 19 | 6 |
| Vũ | 4, 5, 7, 11 | 27 | 5 |
