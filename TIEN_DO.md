# Tiến độ Day 26 — Nhóm 36

Cập nhật lần cuối: commit `TIEN_DO` trên `main`. Xóa tệp này khi nộp bản cuối.

## Đã làm

- **Khung nhóm:** `TEAM.md` đã điền đủ 5 thành viên, khúc frame 0–3, 3–7, 7–11, 11–16, 16–24.
- **Phase 1:** đã push (`nop_bai/p1/1.json`…`5.json`, `goc/`, `nhom.json`); không sửa `nop_bai/p1/` nữa.
- **Phase 2, bản gốc:** 5 tệp `nop_bai/p2/<số>.json` và 5 tệp trong `nop_bai/p2/goc/` đã push.

## Chưa xong

- [ ] **`gid` còn trống ở toàn bộ 69 Track và 45 khối 1-frame** trong `nop_bai/p2/1.json`…`5.json`. Mỗi người tự điền `gid` trên CVAT (kể cả khối 1-frame), lưu, Backup Task rồi đặt lại `annotations.json` vào `nop_bai/p2/<số>.json`. Không sửa `goc/`.
- [ ] `SO_ID.csv` chưa có dòng dữ liệu: ghi một dòng cho mỗi `gid`.
- [ ] `nop_bai/p2/nhom.json` chưa có: sau khi có `gid`, chạy ghép `--track` rồi chép `nhom_p2.json` sang.
- [ ] `khac_biet_p2.csv` có 146 dòng cần xử lý sau khi ghép:

| Vấn đề | Số dòng |
|---|---:|
| `thiếu gid` | 95 |
| Kích thước lệch quá 15% | 23 |
| Hướng lệch quá 15 độ | 6 |
| Chỉ một trong hai người gán (người 2–5 ở frame gối) | 21 |
| Khác lớp Cyclist / Pedestrian | 1 |

- [ ] `QUYET_DINH.md` chưa có dòng quyết định nào.
- [ ] `KIEM_CHEO.md` chưa có dòng kiểm chéo nào.
- [ ] `report/team/group_report.md` còn các chỗ `...`.
- [ ] Chưa có báo cáo cá nhân nào; cần 5 tệp `report/team/<MSSV>_<HoTen>.md`.

## Trạng thái tự kiểm

`python tools/kiem_tra.py --phase 2 --so-nguoi 5` (chạy với `PYTHONUTF8=1` trên Windows) báo **CHƯA ĐẠT: 4 lỗi, 2 cảnh báo**. Lỗi: thiếu `nop_bai/p2/nhom.json`, `SO_ID.csv` trống, báo cáo nhóm còn `...`, thiếu 5 báo cáo cá nhân. Cảnh báo: `QUYET_DINH.md` và `KIEM_CHEO.md` trống.
