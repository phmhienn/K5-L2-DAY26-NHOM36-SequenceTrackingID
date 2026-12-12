# Báo cáo cá nhân — Võ Nguyễn Thành Phát · Day 26

## 1. Thông tin thành viên

- Nhóm 36 (cyberVin) · K5 L2 · STT 1
- Email:
- MSSV 2A202603195 · Frame 0–3 · Tệp `1.json`
- Vai trò theo [phân công nhóm](../../TEAM.md) — Trưởng nhóm, quản lý repo, ghép và push cả hai phase

## 2. Phần việc phụ trách

Tôi phụ trách đoạn mở đầu của chuỗi. Frame 0 nằm trong phần hiệu chỉnh chung, còn frame 3 là nơi tôi bàn giao cho Hiện. Khi ghép, công cụ lấy dữ liệu frame 3 từ bài của tôi. Theo vòng kiểm chéo, tôi được phân công kiểm tra bài của Hiện.

## 3. Kết quả theo từng frame

Bảng dưới đây chỉ tính các frame 0–3 trong khúc phụ trách. Phase 1 dùng commit `a4c8c88`. Cột cuối dùng bản Phase 2 đã đồng bộ và đếm khối đơn, không tính các khối đã thuộc Track.

| Frame | Phase 1 gốc | Phase 1 làm việc | Phase 2 khối đơn |
|---:|---:|---:|---:|
| 0 | 18 | 16 | 0 |
| 1 | 18 | 16 | 0 |
| 2 | 18 | 16 | 0 |
| 3 | 18 | 16 | 0 |
| **Tổng** | **72** | **64** | 0 |

### Hiệu chỉnh và kiểm chéo

Hai frame hiệu chỉnh chung là 0 và 12. Sổ quyết định chưa ghi kết quả của buổi này. Các số liệu dưới đây lấy từ hai lần chạy lại công cụ ghép Phase 1 ở `40b222c` và `a4c8c88`.

Ở frame 3, số dòng cảnh báo giảm từ 19 xuống 10. Bản làm việc của tôi và Hiện đều có 16 khối tại đây. Số lượng bằng nhau vẫn chưa cho biết hai bên có đặt khối cùng vị trí, kích thước và hướng hay không.

### Tracking

Sau khi đồng bộ, bản làm việc có 16 Track và 0 khối đơn. Tại frame 3, bản ghép đã thống nhất hướng của nhóm người đi bộ ID 8–10.

## 4. Bằng chứng

- Phase 1 gồm [bản gốc](../../nop_bai/p1/goc/1.json) và [bản làm việc](../../nop_bai/p1/1.json).
- Phase 2 gồm [bản gốc](../../nop_bai/p2/goc/1.json) và [bản làm việc](../../nop_bai/p2/1.json).

## 5. Tự đánh giá và bài học rút ra

Tôi sẽ lưu bảng cảnh báo cùng mã commit sau mỗi lần ghép. Khi cần xem lại frame 3, cả nhóm có thể mở đúng hai bản đã so sánh và tìm lại từng khối còn bất đồng.