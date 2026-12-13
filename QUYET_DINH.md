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
