# Báo cáo cá nhân — Phạm Trọng Hiện · Day 26

## 1. Thông tin thành viên

- Nhóm 36 (cyberVin) · K5 L2 · STT 2
- Email:
- MSSV 2A202603218 · Frame 3–7 · Tệp `2.json`
- Vai trò theo [phân công nhóm](../../TEAM.md) — Giữ guideline, ghi quyết định vào QUYET_DINH.md

## 2. Phần việc phụ trách

Tôi nhận đoạn từ Phát tại frame 3 và bàn giao cho Huy tại frame 7. Với vai trò giữ quy ước gán nhãn, tôi phụ trách ghi những trường hợp nhóm cần thống nhất vào [sổ quyết định](../../QUYET_DINH.md). Theo vòng kiểm chéo, tôi được phân công kiểm tra bài của Huy.

## 3. Kết quả theo từng frame

Bảng dưới đây chỉ tính các frame 3–7 trong khúc phụ trách. Phase 1 dùng commit `a4c8c88`. Cột cuối dùng bản Phase 2 đã đồng bộ và đếm khối đơn, không tính các khối đã thuộc Track.

| Frame | Phase 1 gốc | Phase 1 làm việc | Phase 2 khối đơn |
|---:|---:|---:|---:|
| 3 | 22 | 16 | 0 |
| 4 | 22 | 16 | 0 |
| 5 | 22 | 16 | 0 |
| 6 | 22 | 15 | 0 |
| 7 | 22 | 15 | 0 |
| **Tổng** | **110** | **78** | 0 |

Cả hai bản Phase 1 còn có 16 khối ngoài khúc, mỗi frame từ 9 đến 24 có một khối. Bản làm việc Phase 2 đã loại 16 khối ngoài khúc và gộp các khối còn lại thành Track trong frame 3–7.

### Hiệu chỉnh và kiểm chéo

Hai frame hiệu chỉnh chung là 0 và 12. Sổ quyết định chưa ghi kết quả của buổi này. Các số liệu dưới đây lấy từ hai lần chạy lại công cụ ghép Phase 1 ở `40b222c` và `a4c8c88`.

Số cảnh báo ở frame 3 giảm từ 19 xuống 10, còn ở frame 7 giảm từ 24 xuống 14. Tại frame 7 từng có một cặp được hai bên gán khác lớp, Cyclist và Pedestrian. Cần xem ảnh camera và các frame liền kề trước khi ghi kết luận.

### Tracking

Sau khi đồng bộ, bản làm việc có 16 Track và 0 khối đơn. Đoạn 3–7 đã nối lại hai người đi cạnh nhau theo vị trí ở từng frame.

## 4. Bằng chứng

- Phase 1 gồm [bản gốc](../../nop_bai/p1/goc/2.json) và [bản làm việc](../../nop_bai/p1/2.json).
- Phase 2 gồm [bản gốc](../../nop_bai/p2/goc/2.json) và [bản làm việc](../../nop_bai/p2/2.json).

## 5. Tự đánh giá và bài học rút ra

Tôi muốn bổ sung vào sổ quyết định một dòng cho từng trường hợp dễ nhầm lớp. Với người đi cùng xe đạp, chi tiết cần ghi là người đó đang ngồi trên xe hay đang dắt xe. Như vậy, người kiểm tra sau có thể đối chiếu lại cách áp dụng quy ước.