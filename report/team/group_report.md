# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: Nhóm 36 (cyberVin) · K5 L2
- Số thành viên: 5
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Nhóm chia chuỗi 25 frame thành năm khúc. Phát và Hiện bàn giao ở frame 3, Hiện và Huy ở frame 7, Huy và Tùng ở frame 11, Tùng và Vũ ở frame 16. Khi ghép bài, công cụ lấy khối tại frame chung từ người phụ trách khúc trước.

Hai frame dùng để hiệu chỉnh chung là 0 và 12. [Sổ quyết định](../../QUYET_DINH.md) chưa có biên bản của buổi hiệu chỉnh. Vì vậy, nhóm chưa thể xác nhận số bất đồng tại buổi đó từ các tệp đã lưu.

## 3. Số liệu bất đồng

| Nguồn | Số dòng công cụ báo | Loại phổ biến nhất |
|---|---:|---|
| Phase 1, commit `40b222c` | 78 | 41 chênh lệch kích thước trên 15% |
| Phase 1, commit `a4c8c88` | 48 | 24 dòng “kích thước lệch quá 15%” |
| Phase 2, commit `a4c8c88` | 146 | 95 dòng thiếu `gid` |
| Phase 2, sau khi đồng bộ 5 tệp cá nhân | 57 | 23 chênh lệch kích thước trên 15% |
| Phase 2 sau Job 61 | 34 | 21 chênh lệch kích thước trên 15% |
| Phase 2 sau kiểm tra quỹ đạo | 0 | Không còn chênh lệch giữa các bản tại frame chung |

Năm tệp làm việc có 70 Track và 5 khối đơn. Sau khi ghép, bản nhóm có 20 Track. Các frame gối dùng chung dữ liệu đã đối chiếu. Kết quả này chưa xác nhận độ chính xác của từng khối trên camera.

## 4. Các trường hợp cần chú ý

- **ID 1, 5 và 6.** Xe đỗ ID 1 ra khỏi ảnh sau frame 13. Hai người ở mép trái còn thấy ở frame 18. Bản làm việc kết thúc hai Track ở đây vì từ frame 19 không còn phân biệt rõ họ trong ảnh, dù LiDAR còn điểm. Cần xem lại mép ảnh nếu có góc camera khác.
- **ID 16 và 20.** Nội suy ID 16 tại frame 8–9 và ID 20 tại frame 22. Đánh dấu không chắc chắn ở cả ba frame. ID 16 tại frame 9 và ID 20 tại frame 22 có ít điểm nên được đánh dấu che khuất.
- **Hai xe đỗ.** ID 19 cũ nhảy từ x gần 31 m sang x gần 39 m. Xe ở 31 m giữ ID 19 và nối với ID 18 cũ sau khi xe xanh đi qua. Vị trí ở frame 17–21 là ước lượng, trong đó frame 17–20 có cờ che khuất. Xe ở 39 m dùng ID 18 từ frame 19.
- **Nhóm đi bộ.** ID 8, 9, 10 đi theo chiều x giảm. Đã sửa các hướng bị lật và nối ID 22 cũ ở frame 24 với ID 8. Từ frame 4, phần ID 15 cũ ở hàng y gần −7,5 m tiếp tục ID 14, còn ID 17 cũ gần −8,2 m tiếp tục ID 15. ID 21 cũ chuyển thành 17.
- **Kích thước.** Dùng một bộ kích thước cho mỗi Track, giữ cao độ đáy khi đổi chiều cao. Với người đi bộ, dùng trung vị từng chiều có giới hạn. Các tệp cá nhân lấy cùng dữ liệu tại frame chung, nên số cảnh báo ghép chỉ đo tính nhất quán sau đồng bộ.

## 5. Phân công và dữ liệu đã lưu

| Thành viên | Frame | Phụ trách | Khối Phase 1 trong bản làm việc | Track Phase 2 | Khối đơn Phase 2 |
|---|---|---|---:|---:|---:|
| Võ Nguyễn Thành Phát | 0–3 | Quản lý repo và ghép bài | 64 | 16 | 0 |
| Phạm Trọng Hiện | 3–7 | Quy ước gán nhãn và sổ quyết định | 94 | 16 | 0 |
| Đặng Minh Huy | 7–11 | Sổ ID và báo cáo nhóm | 66 | 13 | 2 |
| Hà Thanh Tùng | 11–16 | Kích thước, hướng và thống kê bất đồng | 74 | 13 | 2 |
| Trương Tuấn Vũ | 16–24 | Điều phối kiểm chéo và theo dõi sửa lỗi | 83 | 12 | 1 |

Bảng đếm theo từng tệp cá nhân, dùng Phase 1 tại `a4c8c88` và Phase 2 sau khi lọc khúc. Các khúc có frame chung nên tổng số khối cá nhân có thể tính cùng một vật nhiều lần.

## 6. Đề xuất cho lần sau

Ở mỗi frame chung, hai người phụ trách nên lưu một bảng đối chiếu gồm vị trí vật, lớp, kích thước, hướng và ID ở hai phía. Khi có chênh lệch, ghi luôn lý do và kết quả kiểm tra bên cạnh từng dòng. Mỗi lần ghép nên lưu báo cáo theo mã commit để có thể truy lại thay đổi của từng vật.
