# Lab 26 · Nhóm 36 (cyberVin)

K5 · L2 · [K5-L2-DAY26-NHOM36-SequenceTrackingID](https://github.com/phmhienn/K5-L2-DAY26-NHOM36-SequenceTrackingID)

## Phân công hai phase

Mỗi người vẽ cuboid ở Phase 1 và tracking ở Phase 2 trên cùng khúc, tính cả hai đầu. Cột kiểm chéo ghi tên người có bài cần kiểm.

| STT | Họ tên | MSSV | Frame | Tệp mỗi phase | Vai trò | Kiểm bài của |
| --: | ------ | ---- | ----- | ------------- | ------- | ------------ |
| 1 | Võ Nguyễn Thành Phát | 2A202603195 | 0–3 | 1.json | Trưởng nhóm, quản lý repo, ghép và push cả hai phase | Hiện |
| 2 | Phạm Trọng Hiện | 2A202603218 | 3–7 | 2.json | Giữ guideline, ghi quyết định vào QUYET_DINH.md | Huy |
| 3 | Đặng Minh Huy | 2A202603162 | 7–11 | 3.json | Quản lý SO_ID.csv, tổng hợp báo cáo nhóm từ số liệu cả nhóm | Tùng |
| 4 | Hà Thanh Tùng | 2A202603036 | 11–16 | 4.json | So hướng và kích thước ở frame gối, rà hai tệp khac_biet_p*.csv | Vũ |
| 5 | Trương Tuấn Vũ | 2A202603078 | 16–24 | 5.json | Điều phối QC, ghi lỗi và theo dõi sửa trong KIEM_CHEO.md | Phát |

## Bàn giao và kiểm chéo

- Phút 0–40, Phát chuẩn bị ba sổ từ thư mục `mau/`. Cả năm người gán độc lập frame 0 và 12. Hiện ghi các điểm bất đồng và cách nhóm thống nhất.
- Ở cả hai phase, Phát và Hiện đối chiếu frame 3, Hiện và Huy đối chiếu frame 7, Huy và Tùng đối chiếu frame 11, Tùng và Vũ đối chiếu frame 16. So từng vật về lớp, kích thước và hướng. Ở Phase 2, người sau nhận `gid` từ người trước rồi mới cấp số mới và báo Huy cập nhật sổ.
- Trước kiểm chéo, mỗi người lưu bản gốc vào `nop_bai/p1/goc/` hoặc `nop_bai/p2/goc/` theo đúng tên tệp trong bảng. Người kiểm báo lỗi cho Vũ. Chủ khúc tự sửa trên CVAT và chỉ cập nhật bản làm việc ngoài `goc/`.
- Phát ghép theo thứ tự 1–5 và chạy kiểm tra với `--so-nguoi 5`. Tùng ghi số bất đồng lần ghép đầu và lần cuối của từng phase để gửi Huy. Phát push commit `Phase 1` trước phút 130. Sau mốc này cả nhóm giữ nguyên `nop_bai/p1/`.
- Phút 200–225, Phát ghép với `--track`. Vũ kiểm tra bản ghép qua 25 frame, Huy đối chiếu sổ ID. Phút 225–240, Huy hoàn thiện `report/team/group_report.md`, Phát kiểm tra và push bản cuối.

## Trách nhiệm cá nhân

Mỗi người tự viết báo cáo trong `report/team/` theo tên `MSSV_HoTen.md` với họ tên viết liền không dấu, nêu vai trò, khúc phụ trách và bằng chứng thực tế. Từng người tự nộp link repo công khai trên LMS.
