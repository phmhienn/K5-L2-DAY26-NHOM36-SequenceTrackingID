# Báo cáo cá nhân — Trương Tuấn Vũ · Day 26

## 1. Thông tin thành viên

- Nhóm 36 (cyberVin) · K5 L2 · STT 5
- Email:
- MSSV 2A202603078 · Frame 16–24 · Tệp `5.json`
- Vai trò theo [phân công nhóm](../../TEAM.md) — Điều phối QC, ghi lỗi và theo dõi sửa trong KIEM_CHEO.md

## 2. Phần việc phụ trách

Tôi nhận bàn giao từ Tùng ở frame 16 và phụ trách đến hết frame 24. Ngoài phần gán nhãn, tôi phụ trách [biên bản kiểm chéo](../../KIEM_CHEO.md) và theo dõi các trường hợp cần kiểm tra lại sau khi sửa. Theo vòng kiểm chéo, tôi được phân công kiểm tra bài của Phát.

## 3. Kết quả theo từng frame

Bảng dưới đây chỉ tính các frame 16–24 trong khúc phụ trách. Phase 1 dùng commit `a4c8c88`. Cột cuối dùng bản Phase 2 đã đồng bộ và đếm khối đơn, không tính các khối đã thuộc Track.

| Frame | Phase 1 gốc | Phase 1 làm việc | Phase 2 khối đơn |
|---:|---:|---:|---:|
| 16 | 8 | 9 | 1 |
| 17 | 8 | 11 | 0 |
| 18 | 8 | 11 | 0 |
| 19 | 7 | 9 | 0 |
| 20 | 9 | 10 | 0 |
| 21 | 8 | 9 | 0 |
| 22 | 8 | 8 | 0 |
| 23 | 6 | 8 | 0 |
| 24 | 7 | 8 | 0 |
| **Tổng** | **69** | **83** | 1 |

### Hiệu chỉnh và kiểm chéo

Hai frame hiệu chỉnh chung là 0 và 12. Sổ quyết định chưa ghi kết quả của buổi này. Các số liệu dưới đây lấy từ hai lần chạy lại công cụ ghép Phase 1 ở `40b222c` và `a4c8c88`.

Ở frame 16, số dòng cảnh báo giảm từ 14 xuống 8. Trong đoạn của tôi, thay đổi lớn nhất về số lượng nằm ở frame 17 và 18. Mỗi frame tăng từ 8 lên 11 khối. Cần xem lại từng vật khi đánh giá các thay đổi này.

### Tracking

Sau khi đồng bộ, bản làm việc có 12 Track và 1 khối đơn. Xe đỗ gần x = 31 m giữ ID 19. Cần rà phần nội suy khi xe xanh che khuất và ID 20 tại frame 22.

## 4. Bằng chứng

- Phase 1 gồm [bản gốc](../../nop_bai/p1/goc/5.json) và [bản làm việc](../../nop_bai/p1/5.json).
- Phase 2 gồm [bản gốc](../../nop_bai/p2/goc/5.json) và [bản làm việc](../../nop_bai/p2/5.json).

## 5. Tự đánh giá và bài học rút ra

Tôi sẽ tách hai việc trong biên bản là ghi nhận chênh lệch và xác nhận sau khi kiểm tra lại. Với frame 16, tôi sẽ ghi kèm vị trí vật để Tùng và tôi cùng tìm được đúng khối khi chuyển qua frame 15 và 17.