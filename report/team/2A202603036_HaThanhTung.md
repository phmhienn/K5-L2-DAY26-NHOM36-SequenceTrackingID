# Báo cáo cá nhân — Hà Thanh Tùng

## 1. Thông tin thành viên

- Họ tên: Hà Thanh Tùng
- MSSV: 2A202603036
- Email: (điền email noreply của GitHub)
- STT trong nhóm (khớp `<số>.json`): 4
- Khúc phụ trách (frame): 11–16 (kể cả frame gối 11 và 16)
- Vai trò trong nhóm: So hướng và kích thước ở frame gối, rà hai tệp `khac_biet_p*.csv`

## 2. Phần việc phụ trách

Đối chiếu hướng (yaw) và kích thước cuboid tại 4 frame nối theo [PHOI_HOP.md](../../PHOI_HOP.md), rà soát toàn bộ dòng trong `khac_biet_p1.csv` và `khac_biet_p2.csv` để theo dõi tiến độ xử lý, ghi số bất đồng lần ghép đầu và lần cuối cho Huy.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** gán độc lập frame 0 và 12 trong `P1`, đối chiếu với Huy tại frame 11.
- **Phase 1 (cuboid):** vẽ cuboid khúc 11–16 gồm 102 khối (`nop_bai/p1/goc/4.json`: 66 Pedestrian, 24 Car, 6 Cyclist, 6 Truck).
- **Kiểm chéo & sửa lỗi:** xử lý frame 11 với Huy (6 dòng "chỉ người 4 gán" và các dòng kích thước/hướng lệch) và frame 16 với Vũ trong `khac_biet_p1.csv`/`khac_biet_p2.csv` (10 dòng "chỉ người 4 gán" tại frame 16, kích thước lệch Car/Van/Pedestrian); tổng hợp số dòng bất đồng cả hai phase báo Huy.
- **Phase 2 (tracking & `gid`):** gộp Track cho khúc 11–16, tệp làm việc `nop_bai/p2/4.json` có 12 Track + 3 khối 1-frame, gid điền đủ.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Ghi nhận khác: số liệu bất đồng trong `report/team/group_report.md` (mục 3), các frame nối trong `khac_biet_p*.csv`

## 5. Tự đánh giá và bài học rút ra

- Công việc rà `khac_biet_p*.csv` giúp nhóm đo được tiến độ bất đồng (146 xuống 49 dòng ở Phase 2) và phát hiện sớm các cặp lệch kích thước/hướng ở 4 frame nối.
- Khúc 11–16 vẽ 102 khối; ở frame 16 còn thiếu đối chiếu với Vũ (10 dòng "chỉ một người gán") — bài học: so từng vật ngay tại frame gối trước khi kết thúc khúc.
- Chốt quy cách so hướng và kích thước theo `PHOI_HOP.md` giúp các frame 3, 7, 11, 16 nhất quán hơn giữa các thành viên.