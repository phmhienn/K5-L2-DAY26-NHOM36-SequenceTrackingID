# Báo cáo cá nhân — Hà Thanh Tùng

## 1. Thông tin thành viên

- Họ tên: Hà Thanh Tùng
- MSSV: 2A202603036
- Email: tunggc.161@gmail.com
- STT trong nhóm (khớp `<số>.json`): 4
- Khúc phụ trách (frame): 11–16 (kể cả frame gối 11 và 16)
- Vai trò trong nhóm: So hướng và kích thước ở frame gối, rà hai tệp `khac_biet_p*.csv`

## 2. Phần việc phụ trách

Tôi phụ trách gán nhãn và theo dõi các đối tượng từ frame 11 đến frame 16 trong cả hai Phase. Đồng thời, tôi kiểm tra kích thước và hướng (yaw) của cuboid tại 4 frame giao nhau (3, 7, 11, 16), đặc biệt phối hợp với Huy tại frame 11 và Vũ tại frame 16 để đảm bảo tính nhất quán của đối tượng và gid.

Ngoài ra, tôi rà soát hai tệp khac_biet_p1.csv và khac_biet_p2.csv, thống kê các trường hợp sai lệch về kích thước, hướng, phân loại và ID, sau đó tổng hợp số liệu trước và sau khi ghép để Huy cập nhật vào báo cáo nhóm.
## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** gán độc lập frame 0 và 12 trong `P1`, đối chiếu với Huy tại frame 11.
- **Phase 1 (cuboid):** vẽ cuboid khúc 11–16 gồm 102 khối (`nop_bai/p1/goc/4.json`: 66 Pedestrian, 24 Car, 6 Cyclist, 6 Truck).
- **Kiểm chéo & sửa lỗi:** Đối chiếu frame 11 với Huy và frame 16 với Vũ. Sau khi thêm frame 11, hai khối còn lệch kích thước là Cyclist 12 và Pedestrian 16. Frame 16 có 5 vật chỉ một bên gán và 6 dòng lệch kích thước.
- **Phase 2 (tracking & `gid`):** gộp Track cho khúc 11–16, tệp làm việc `nop_bai/p2/4.json` có 13 Track + 3 khối 1-frame, gid điền đủ.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Ghi nhận khác: số liệu bất đồng trong `report/team/group_report.md` (mục 3), các frame nối trong `khac_biet_p*.csv`

## 5. Tự đánh giá và bài học rút ra

- Công việc rà `khac_biet_p*.csv` giúp nhóm đo được tiến độ bất đồng (146 xuống 49, rồi 39 và 0 dòng ở Phase 2) và phát hiện sớm các cặp lệch kích thước/hướng ở 4 frame nối.
- Khúc 11–16 vẽ 102 khối; ở frame 16 từng có 5 dòng chỉ một người gán trong Phase 2 — bài học: so từng vật ngay tại frame gối trước khi kết thúc khúc.
- Chốt quy cách so hướng và kích thước theo `PHOI_HOP.md` giúp các frame 3, 7, 11, 16 nhất quán hơn giữa các thành viên.
