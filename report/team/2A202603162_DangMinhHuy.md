# Báo cáo cá nhân — Đặng Minh Huy · Day 26

## 1. Thông tin thành viên

- Nhóm 36 (cyberVin) · K5 L2 · STT 3
- Email:
- MSSV 2A202603162 · Frame 7–11 · Tệp `3.json`
- Vai trò theo [phân công nhóm](../../TEAM.md) — Quản lý SO_ID.csv, tổng hợp báo cáo nhóm từ số liệu cả nhóm

## 2. Phần việc phụ trách

Tôi nhận bàn giao từ Hiện ở frame 7 và chuyển tiếp cho Tùng ở frame 11. Phần việc chung của tôi là quản lý [sổ ID](../../SO_ID.csv) và tổng hợp số liệu từ các thành viên vào [báo cáo nhóm](group_report.md). Theo vòng kiểm chéo, tôi được phân công kiểm tra bài của Tùng.

## 3. Kết quả theo từng frame

Bảng dưới đây chỉ tính các frame 7–11 trong khúc phụ trách. Phase 1 dùng commit `a4c8c88`. Cột cuối dùng bản Phase 2 đã đồng bộ và đếm khối đơn, không tính các khối đã thuộc Track.

| Frame | Phase 1 gốc | Phase 1 làm việc | Phase 2 khối đơn |
|---:|---:|---:|---:|
| 7 | 20 | 14 | 2 |
| 8 | 20 | 13 | 0 |
| 9 | 20 | 13 | 0 |
| 10 | 21 | 13 | 0 |
| 11 | 21 | 13 | 0 |
| **Tổng** | **102** | **66** | 2 |

### Hiệu chỉnh và kiểm chéo

Hai frame hiệu chỉnh chung là 0 và 12. Sổ quyết định chưa ghi kết quả của buổi này. Các số liệu dưới đây lấy từ hai lần chạy lại công cụ ghép Phase 1 ở `40b222c` và `a4c8c88`.

Số cảnh báo tại frame 7 giảm từ 24 xuống 14, còn tại frame 11 giảm từ 21 xuống 16. Riêng frame 11, bản làm việc của tôi có 13 khối trong khi bản của Tùng có 17. Chênh lệch bốn khối này chưa đủ để kết luận bên nào gán thiếu.

### Tracking

Sau khi đồng bộ, bản làm việc có 13 Track và 2 khối đơn. Cần lưu ý ID 16 tại frame 8 và 9 vì vị trí được nội suy.

## 4. Bằng chứng

- Phase 1 gồm [bản gốc](../../nop_bai/p1/goc/3.json) và [bản làm việc](../../nop_bai/p1/3.json).
- Phase 2 gồm [bản gốc](../../nop_bai/p2/goc/3.json) và [bản làm việc](../../nop_bai/p2/3.json).

## 5. Tự đánh giá và bài học rút ra

Khi bàn giao, tôi sẽ đối chiếu từng ID với lớp, vị trí và khoảng frame xuất hiện. Trong bản thử, ID 7 đi kèm hai khối ở các frame 8–11. Trường hợp này cho thấy cần kiểm tra cả những ID đã được điền trước khi ghi vào sổ chung.