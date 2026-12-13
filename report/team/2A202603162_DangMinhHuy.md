# Báo cáo cá nhân — Đặng Minh Huy

## 1. Thông tin thành viên

- Họ tên: Đặng Minh Huy
- MSSV: 2A202603162
- Email: huyd26566@gmail.com
- STT trong nhóm (khớp `<số>.json`): 3
- Khúc phụ trách (frame): 7–11 (kể cả frame gối 7 và 11)
- Vai trò trong nhóm: Quản lý `SO_ID.csv`, tổng hợp báo cáo nhóm từ số liệu cả nhóm

## 2. Phần việc phụ trách

Cập nhật sổ `gid` (`SO_ID.csv`) khi nhóm cấp số mới tại các frame nối, tổng hợp số liệu bất đồng từ `khac_biet_p1.csv`/`khac_biet_p2.csv` vào báo cáo nhóm, được Phát kiểm bài ở frame 11.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** gán độc lập frame 0 và 12 trong `P1`, đối chiếu với Tùng tại frame 11.
- **Phase 1 (cuboid):** vẽ cuboid khúc 7–11 gồm 102 khối (`nop_bai/p1/goc/3.json`: 77 Pedestrian, 15 Car, 5 Truck, 5 Cyclist).
- **Kiểm chéo & sửa lỗi:** xử lý frame 7 với Hiện (lớp Cyclist/Pedestrian gid 12 tại (22.4, 4.1), 2 dòng "chỉ người 3 gán") và frame 11 với Tùng trong `khac_biet_p1.csv`/`khac_biet_p2.csv` (12 dòng "chỉ người 3 gán" trước khi bổ sung frame 11 tại frame 11).
- **Phase 2 (tracking & `gid`):** gộp Track cho khúc 7–11, tệp làm việc `nop_bai/p2/3.json` có 13 Track + 8 khối 1-frame, gid điền đủ; giữ sổ `SO_ID.csv` khớp với `gid` trong các tệp nộp.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác: `SO_ID.csv` (quản lý toàn sổ, cột `nguoi_cap`), `report/team/group_report.md` (số liệu tổng hợp)

## 5. Tự đánh giá và bài học rút ra

- Quản lý sổ `SO_ID.csv` nhưng ban đầu sổ có 6 dòng gid không khớp tệp nào (gid 23–28); sau khi nhóm sửa gid phải viết lại sổ khớp 100% — bài học: sổ phải cập nhật ngay từng lần cấp, không để dồn.
- Khúc 7–11 vẽ 102 khối và là khúc có nhiều bất đồng nhất ở frame 11 (12 dòng "chỉ người 3 gán" trước khi bổ sung frame 11); ban đầu thiếu khối cho frame gối — cần nhớ quy tắc: khúc mình phải gán cả hai đầu kể cả frame người kế bên cũng vẽ.
- Nhận diện đúng việc tách xe (34.7, 3.5) khỏi chuỗi xe gid 11 nhờ đối chiếu với dữ liệu Phase 1 — kỹ năng đối chiếu liên phase hữu ích cho cả nhóm.
