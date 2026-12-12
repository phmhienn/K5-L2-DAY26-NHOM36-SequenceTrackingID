# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: Nhóm 36 (cyberVin) — K5-L2-DAY26-SequenceTrackingID
- Số thành viên: 5
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Cả nhóm gán độc lập frame 0 và frame 12 trong task `P1` rồi đối chiếu theo [PHOI_HOP.md](../../PHOI_HOP.md). Số dòng bất đồng đo được bằng `tools/ghep.py` ở lần ghép đầu tiên: Phase 1 là 48 dòng (khác biệt tập trung ở frame gối 3, 7, 11, 16 — nhiều nhất là kích thước/hướng pedestrian lệch >15%), Phase 2 là 146 dòng do toàn bộ 69 Track và 45 khối 1-frame chưa có `gid`, kèm 21 dòng "chỉ một người gán" ở frame gối.

Quy ước chung của nhóm đã ghi vào [SO_ID.csv](../../SO_ID.csv): người trước cấp `gid` cho vật ở frame gối, người sau nhận tiếp rồi mới cấp số mới cho vật của mình; mỗi `gid` chỉ dùng cho một vật một lớp. Kết quả đối chiếu cụ thể frame 0/12 (ý kiến từng người) ghi trong sổ quyết định [QUYET_DINH.md](../../QUYET_DINH.md).

## 3. Số liệu bất đồng trước và sau xử lý

Ghi số dòng trong `khac_biet_p1.csv` và `khac_biet_p2.csv` ở lần ghép đầu tiên và sau khi cả nhóm sửa xong:

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | không còn bản ghi lần ghép đầu | 48 | Kích thước lệch quá 15% (Pedestrian ở frame gối) |
| Phase 2 (`khac_biet_p2.csv`) | 146 | 49 | Thiếu `gid` (95 dòng) trước khi nhóm điền đủ `gid` cho 69 Track + 45 khối 1-frame |

Ghi chú Phase 2: sau khi nhóm điền `gid` theo `SO_ID.csv` và sửa các trùng lặp (gid 2, gid 17/12, tách xe gid 27), `khac_biet_p2.csv` còn 49 dòng: 23 dòng kích thước lệch >15%, 6 dòng hướng lệch >15° (chờ chỉnh hình học trên CVAT) và 20 dòng "chỉ một người gán" / "khác gid: 11/27" ở frame gối (chờ người kế bên bổ sung khối). Bản ghép cuối `nop_bai/p2/nhom.json` có 24 Track, không còn gid trùng hay một-gid-nhiều-lớp.

## 4. Ba ca khó nhất

Nêu 3 trường hợp khó nhất nhóm gặp phải (ghi rõ frame, vật / `gid`, các ý kiến khác nhau, cách nhóm chốt và lý do):

1. `gid` của Cyclist (gid 12, người 1 cấp, khúc 0–14) tại frame 7: người 2 và người 3 gán cùng vị trí (22.4, 4.1) thành hai lớp khác nhau — `khac_biet_p2.csv` ghi lỗi "khác lớp: Cyclist / Pedestrian". Nhóm đối chiếu ảnh camera, chốt vật là Cyclist: giữ Track gid 12, xóa khối Pedestrian trùng của người 3.

2. Cấp trùng `gid` tại frame gối 4–6: pedestrian của người 2 dùng gid 2 trùng với Track (11.4, -8.2) của người 1, đồng thời cyclist đứng yên frame 9–24 của người 2 dùng gid 17 trùng pedestrian mới — sinh nhiều dòng "một gid cho hai khối" và "một gid có nhiều lớp". Cách xử lý: pedestrian đi dọc nhận gid 18, pedestrian mới (13.8, -7.5) nhận gid 17, cyclist nhận gid 23, ghi lại toàn bộ trong `SO_ID.csv`.

3. Hai xe trên đường (x) ở frame 7–23: xe người 1 (41.2, 3.2) và xe người 3/5 (34.7 → 26.2, 3.5 → 3.9) bị nhầm là một chuỗi. Nhóm đối chiếu `nop_bai/p1/nhom.json`: xe gid 11 chỉ xuất hiện frame 0–8 rồi ra khỏi vùng, xe của người 3/5 là vật khác — cấp `gid` mới 27 cho xe này; bản ghép cuối có Track riêng cho cả hai xe (gid 11: frame 0–8, gid 27: frame 7–23).

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

Những quy ước nào nhóm thấy nên bổ sung vào `GUIDELINE.md` hoặc quy trình kiểm chéo để giảm sai lệch giữa các thành viên:

- Chốt trước bảng "lớp chuẩn" cho các vật hay nhầm (Cyclist/Pedestrian xa camera) ngay ở buổi hiệu chỉnh frame 0/12 để khỏi sửa lại ở Phase 2.
- Quy tắc đặt tên `gid`: mỗi người chỉ cấp số mới cho vật xuất hiện đầu tiên trong khúc của mình, đối chiếu `SO_ID.csv` ngay sau khi gán xong một frame để tránh cấp trùng ở frame gối.
- Kiểm chéo sớm hơn: so kích thước/hướng ngay tại frame gối trước khi chuyển khúc, vì phần lớn bất đồng Phase 1 (48 dòng) nằm đúng ở 4 frame nối 3, 7, 11, 16.
