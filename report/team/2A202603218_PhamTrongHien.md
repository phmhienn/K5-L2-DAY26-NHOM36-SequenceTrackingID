# Báo cáo cá nhân — Phạm Trọng Hiện

## 1. Thông tin thành viên

- Họ tên: Phạm Trọng Hiện
- MSSV: 2A202603218
- Email: (điền email noreply của GitHub)
- STT trong nhóm (khớp `<số>.json`): 2
- Khúc phụ trách (frame): 3–7 (kể cả frame gối 3 và 7)
- Vai trò trong nhóm: Giữ guideline, ghi quyết định vào `QUYET_DINH.md`

## 2. Phần việc phụ trách

Theo dõi và đảm bảo nhóm làm đúng [GUIDELINE.md](../../GUIDELINE.md), ghi lại các chốt quyết định của nhóm vào sổ, kiểm bài của Huy ở frame 7 theo phân công kiểm chéo trong `TEAM.md`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** gán độc lập frame 0 và 12 trong `P1`, đối chiếu với Phát tại frame 3; ghi bất đồng vào sổ quyết định.
- **Phase 1 (cuboid):** vẽ cuboid khúc 3–7 gồm 126 khối (`nop_bai/p1/goc/2.json`: 80 Pedestrian, 15 Car, 5 Truck, 26 Cyclist); cấp các `gid` vật mới trong khúc (17, 18 cho pedestrian mới vào frame 4–6, 23 cho cyclist frame 9–24) theo `SO_ID.csv`.
- **Kiểm chéo & sửa lỗi:** xử lý bất đồng frame 3 với Phát (8 dòng kích thước/hướng lệch trong `khac_biet_p1.csv`/`khac_biet_p2.csv`) và frame 7 với Huy (lớp Cyclist/Pedestrian gid 12 tại (22.4, 4.1), 2 dòng "chỉ người 2 gán").
- **Phase 2 (tracking & `gid`):** gộp Track cho khúc 3–7, gộp các khối 1-frame tại frame gối thành Track chung qua `gid`; tệp làm việc `nop_bai/p2/2.json` có 15 Track + 23 khối 1-frame, gid điền đủ.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Ghi nhận khác: `QUYET_DINH.md`, `SO_ID.csv` (người cấp gid 17, 18, 23), các dòng kiểm chéo frame 3 và 7 trong `khac_biet_p*.csv`

## 5. Tự đánh giá và bài học rút ra

- Khúc 3–7 là khúc đông người nhất (126 khối, trong đó 26 Cyclist) nhưng giữ được Track nối liền mạch qua frame 7 với Huy sau khi thống nhất vật (22.4, 4.1) là Cyclist.
- Mắc lỗi cấp trùng gid (dùng gid 2 và 17 cho vật của mình khi chưa đối chiếu sổ); đã sửa bằng cách tách gid 17, 18, 23 — bài học: không cấp số mới nếu chưa kiểm `SO_ID.csv`.
- Phần giữ guideline giúp nhóm có sổ quyết định đầy đủ 7 dòng; rút kinh nghiệm: ghi sổ ngay tại buổi hiệu chỉnh thay vì cuối ngày.