# Báo cáo cá nhân — Hà Thanh Tùng · 2A202603036

## 1. Thông tin thành viên

- Họ tên: Hà Thanh Tùng
- MSSV: 2A202603036
- Email: tunggc.161@gmail.com
- STT trong nhóm (khớp `4.json`): 4
- Khúc phụ trách (frame): 11–16
- Vai trò trong nhóm: Đối chiếu hướng và kích thước Cuboid tại các frame gối, thống kê bất đồng của hai phase

## 2. Phần việc phụ trách

Theo [phân công nhóm](../../TEAM.md), tôi phụ trách frame 11–16, đối chiếu frame 11 với Huy và frame 16 với Vũ. Tôi được giao kiểm chéo khúc 16–24 của Vũ và tổng hợp số bất đồng từng phase cho Huy.

## 3. Đóng góp cụ thể

### Hiệu chỉnh và gán khối

Hai frame hiệu chỉnh chung của nhóm là 0 và 12. Trong phần bài của tôi chỉ có frame 12. Ở frame này, bản gốc có 17 khối và bản làm việc có 13 khối. Sổ quyết định của nhóm chưa ghi kết quả buổi hiệu chỉnh nên tôi chưa có số liệu để so sánh cách gán của cả năm người ở hai frame này.

Ở Phase 1, bản gốc của tôi có 102 khối, chia đều cho sáu frame. Bản làm việc tại commit `a4c8c88` có 74 khối. Tôi tách số liệu theo từng frame để thấy rõ chỗ nào thay đổi nhiều nhất.

| Frame | 11 | 12 | 13 | 14 | 15 | 16 | Tổng |
|---|---:|---:|---:|---:|---:|---:|---:|
| Bản gốc | 17 | 17 | 17 | 17 | 17 | 17 | 102 |
| Bản làm việc | 17 | 13 | 12 | 10 | 10 | 12 | 74 |

### Đối chiếu với Huy và Vũ

Ở frame 11, số cảnh báo giữa bài của Huy và bài của tôi giảm từ 21 xuống 16. Ở frame 16, số cảnh báo giữa bài của tôi và bài của Vũ giảm từ 14 xuống 8. Hai lần thống kê dùng dữ liệu tại `40b222c` và `a4c8c88`. Một khối có thể bị báo cả kích thước lẫn hướng, nên tôi tính theo số dòng cảnh báo. Biên bản kiểm chéo chưa ghi từng trường hợp đã sửa.

### Tracking

Sau khi đồng bộ, bản làm việc có 13 Track và 2 khối đơn. Có 12 Track nối qua frame 11–12. Tại frame 16, xe đỗ gần x = 31 m giữ ID 19.

## 4. Bằng chứng

- Phase 1 gồm [bản gốc](../../nop_bai/p1/goc/4.json) và [bản làm việc](../../nop_bai/p1/4.json).
- Phase 2 gồm [bản gốc](../../nop_bai/p2/goc/4.json) và [bản làm việc](../../nop_bai/p2/4.json).
- [Biên bản kiểm chéo](../../KIEM_CHEO.md) và [sổ ID](../../SO_ID.csv) là nơi nhóm ghi kết quả xác minh.

## 5. Tự đánh giá và bài học rút ra

Điểm tôi cần chú ý nhất là frame 11. Cả hai bản của tôi đều có 17 khối ở frame này, nhưng khi ghép với bài của Huy vẫn còn 16 cảnh báo. Chỉ nhìn số lượng khối thì rất dễ bỏ qua chênh lệch về kích thước và hướng.

Nếu làm lại, tôi sẽ ghi từng trường hợp ngay lúc đối chiếu, kèm vị trí của vật và kết quả sau khi kiểm tra. Cách này giúp tôi giải thích được vì sao hai bản khác nhau và bàn giao các khối đơn ở frame 16 cho Vũ rõ ràng hơn.