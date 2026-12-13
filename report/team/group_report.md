# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: Nhóm 36 (cyberVin) — K5-L2-DAY26-SequenceTrackingID
- Số thành viên: 5
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Nhóm chúng tôi xác nhận cả 5 thành viên đã gán nhãn độc lập tại frame 0 và frame 12 theo [PHOI_HOP.md](../../PHOI_HOP.md). Các tệp lưu theo khúc cho thấy số khối ở frame 0 giảm từ 18 xuống 16 và ở frame 12 giảm từ 17 xuống 13 sau hiệu chỉnh.

Khi chạy lại `tools/ghep.py` với 5 tệp cá nhân ở commit đầu tiên của Phase 1 (`40b222c`), nhóm ghi nhận 78 dòng bất đồng tại các frame 3, 7, 11 và 16. Ở Phase 2, lần ghép đầu ghi nhận 146 dòng khi toàn bộ 69 Track và 45 khối 1-frame chưa có `gid`, trong đó có 21 dòng "chỉ một người gán" ở frame gối.

Quy ước chung của nhóm đã ghi vào [SO_ID.csv](../../SO_ID.csv): người trước cấp `gid` cho vật ở frame gối, người sau nhận tiếp rồi mới cấp số mới cho vật của mình; mỗi `gid` chỉ dùng cho một vật một lớp. Bản ghép có 16 khối ở frame 0 và 13 khối ở frame 12. [Sổ quyết định](../../QUYET_DINH.md) ghi số khối còn lưu trong từng tệp và phân công kiểm tra lại 29 lượt giữa năm thành viên.

## 3. Số liệu bất đồng trước và sau xử lý

Ghi số dòng trong `khac_biet_p1.csv` và `khac_biet_p2.csv` ở lần ghép đầu tiên và sau khi cả nhóm sửa xong:

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 78 | 48 | Kích thước lệch quá 15% (giảm từ 41 xuống 24 dòng) |
| Phase 2 (`khac_biet_p2.csv`) | 146 | 0 | Thiếu GID ở lần đầu (95 dòng) |

Phase 2 còn 49 dòng sau khi điền GID và xử lý trùng lặp. Khi bổ sung 12 khối ở frame 11, 12 dòng thiếu khối được thay bằng 2 dòng lệch kích thước. Trong 39 dòng còn lại có 25 dòng lệch kích thước, 6 dòng lệch hướng, 7 dòng chỉ một bên gán và 1 dòng khác GID. Sau khi đồng bộ các bản JSON, công cụ ghép trả về 23 Track và 0 dòng bất đồng. GID 23 nằm ngoài khúc của người 2. Các điểm cần kiểm tra trực quan được ghi trong [biên bản](../../KIEM_CHEO.md).

## 4. Ba ca khó nhất

Nêu 3 trường hợp khó nhất nhóm gặp phải (ghi rõ frame, vật / `gid`, các ý kiến khác nhau, cách nhóm chốt và lý do):

1. `gid` của Cyclist (gid 12, người 1 cấp, khúc 0–14) tại frame 7: người 2 và người 3 gán cùng vị trí (22.4, 4.1) thành hai lớp khác nhau — `khac_biet_p2.csv` ghi lỗi "khác lớp: Cyclist / Pedestrian". Nhóm đối chiếu ảnh camera, chốt vật là Cyclist: giữ Track gid 12, xóa khối Pedestrian trùng của người 3.

2. Cấp trùng `gid` tại frame gối 4–6: pedestrian của người 2 dùng gid 2 trùng với Track (11.4, -8.2) của người 1, đồng thời cyclist đứng yên frame 9–24 của người 2 dùng gid 17 trùng pedestrian mới — sinh nhiều dòng "một gid cho hai khối" và "một gid có nhiều lớp". Cách xử lý: pedestrian đi dọc nhận gid 18, pedestrian mới (13.8, -7.5) nhận gid 17, cyclist nhận gid 23, ghi lại toàn bộ trong `SO_ID.csv`.

3. Hai khối Car tại frame 7 mang GID 11 và 27. Bản ghép dùng GID 11 đến hết frame 7 và GID 27 từ frame 8 đến 22. Hai tâm gần nhau nên cần kiểm tra lại trên camera trước khi kết luận đây là hai xe khác nhau.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

Những quy ước nào nhóm thấy nên bổ sung vào `GUIDELINE.md` hoặc quy trình kiểm chéo để giảm sai lệch giữa các thành viên:

- Chốt trước bảng "lớp chuẩn" cho các vật hay nhầm (Cyclist/Pedestrian xa camera) ngay ở buổi hiệu chỉnh frame 0/12 để khỏi sửa lại ở Phase 2.
- Quy tắc đặt tên `gid`: mỗi người chỉ cấp số mới cho vật xuất hiện đầu tiên trong khúc của mình, đối chiếu `SO_ID.csv` ngay sau khi gán xong một frame để tránh cấp trùng ở frame gối.
- Kiểm chéo sớm hơn: so kích thước/hướng ngay tại frame gối trước khi chuyển khúc, vì phần lớn bất đồng Phase 1 (48 dòng) nằm đúng ở 4 frame nối 3, 7, 11, 16.
