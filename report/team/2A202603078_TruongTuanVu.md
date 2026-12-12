# Báo cáo cá nhân — Trương Tuấn Vũ

## 1. Thông tin thành viên

- Họ tên: Trương Tuấn Vũ
- MSSV: 2A202603078
- Email: (điền email noreply của GitHub)
- STT trong nhóm (khớp `<số>.json`): 5
- Khúc phụ trách (frame): 16–24 (kể cả frame gối 16)
- Vai trò trong nhóm: Điều phối QC, ghi lỗi và theo dõi sửa trong `KIEM_CHEO.md`

## 2. Phần việc phụ trách

Điều phối kiểm chéo: tiếp nhận lỗi từ những người kiểm, ghi vào sổ `KIEM_CHEO.md`, theo dõi chủ khúc sửa xong mới cho chốt; được Hiện kiểm bài; kiểm tra bản ghép Phase 2 qua 25 frame với Color by → Instance ở phút 200–225.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** gán độc lập frame 0 và 12 trong `P1`, đối chiếu với Tùng tại frame 16.
- **Phase 1 (cuboid):** vẽ cuboid khúc 16–24 gồm 69 khối (`nop_bai/p1/goc/5.json`: 36 Pedestrian, 33 Car).
- **Kiểm chéo & sửa lỗi:** xử lý frame 16 với Tùng (5 dòng "chỉ người 5 gán"/"chỉ người 4 gán" và kích thước lệch Van/Car/Pedestrian trong `khac_biet_p1.csv`/`khac_biet_p2.csv`); điều phối ghi vàtheo dõi các lỗi này trong sổ.
- **Phase 2 (tracking & `gid`):** gộp Track cho khúc 16–24, cấp `gid` 22 cho Car mới vào tại frame 19; tệp làm việc `nop_bai/p2/5.json` có 12 Track + 14 khối 1-frame, gid điền đủ; tua bản ghép qua 25 frame tìm chỗ đổi màu bất thường.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/5.json`, `nop_bai/p2/goc/5.json`
- Bản sau sửa: `nop_bai/p1/5.json`, `nop_bai/p2/5.json`
- Ghi nhận khác: `KIEM_CHEO.md`, `SO_ID.csv` (người cấp gid 22), các frame nối trong `khac_biet_p*.csv`

## 5. Tự đánh giá và bài học rút ra

- Khúc 16–24 là khúc dài nhất (69 khối, 9 frame) và là khúc cuối nên chịu nhiều dòng kiểm chéo nhất (15 dòng ở frame 16); giữ được Track vật mới gid 22 vào frame 19 và gid 20, 21 nối tiếp từ người Tùng.
- Kiểm bản ghép Phase 2 qua 25 frame với Color by → Instance phát hiện chỗ nối bất thường ở frame 7–8, giúp nhóm chốt tách gid 27 — vai trò QC phát huy tác dụng.
- Sổ `KIEM_CHEO.md` ghi 10 dòng đầy đủ cả hai phase; bài học: nên ghi kèm trạng thái "đã sửa" ngay khi chủ khúc xong để khỏi truy vết lại.