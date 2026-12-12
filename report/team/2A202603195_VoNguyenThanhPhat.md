# Báo cáo cá nhân — Võ Nguyễn Thành Phát

## 1. Thông tin thành viên

- Họ tên: Võ Nguyễn Thành Phát
- MSSV: 2A202603195
- Email: (điền email noreply của GitHub)
- STT trong nhóm (khớp `<số>.json`): 1
- Khúc phụ trách (frame): 0–3 (kể cả frame gối 3)
- Vai trò trong nhóm: Trưởng nhóm, quản lý repo, ghép và push cả hai phase

## 2. Phần việc phụ trách

Quản lý repo fork của nhóm, chạy `tools/ghep.py` và `tools/kiem_tra.py` cho cả hai phase, push commit `Phase 1` trước phút 130 và bản cuối, điều phối lịch ghép và tự kiểm theo [SUBMISSION.md](../../SUBMISSION.md).

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** gán độc lập frame 0 và 12 trong `P1`, đối chiếu kết quả với Hiện tại frame 3 theo phân công.
- **Phase 1 (cuboid):** vẽ cuboid khúc 0–3 gồm 72 khối (`nop_bai/p1/goc/1.json`: 52 Pedestrian, 12 Car, 4 Truck, 4 Cyclist); cấp 16 `gid` đầu tiên (gid 1–16) cho các vật hiện từ frame 0 theo `SO_ID.csv`.
- **Kiểm chéo & sửa lỗi:** xử lý các dòng bất đồng frame 3 với Hiện trong `khac_biet_p1.csv`/`khac_biet_p2.csv` (kích thước/hướng pedestrian lệch, Cyclist gid 12 tại frame 7); chạy ghép và báo cáo số dòng cho nhóm.
- **Phase 2 (tracking & `gid`):** gộp Track cho khúc 0–3 (16 Track trong `nop_bai/p2/1.json`, gid điền đủ 16/16), chạy ghép `--track` 5 tệp và chép `nhom_p2.json` thành `nop_bai/p2/nhom.json` (27 Track).

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Ghi nhận khác: `SO_ID.csv` (người cấp gid 1–16), các tệp ghép `nhom_p1.json`, `nop_bai/p2/nhom.json`

## 5. Tự đánh giá và bài học rút ra

(Thành viên tự viết.)