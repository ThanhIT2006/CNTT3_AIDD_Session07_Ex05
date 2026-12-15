# Báo cáo kiểm tra đổi phòng

## Rà soát báo cáo trước

Báo cáo cũ chỉ ghi `npm run build` và gọi thử đổi sang một phòng trống. Vì vậy tiêu chí 2, 3, 4 và 5 chưa thật sự được kiểm tra. Tiêu chí 1 mới chỉ được thử ở mức gọi đổi phòng; báo cáo không chứng minh thẻ hoặc dữ liệu sau đổi đã được kiểm tra. Kết luận cũ “1 đến 5 đạt” không có đủ bằng chứng.

## Kết quả kiểm tra lại

Dữ liệu kiểm tra được dựng trong SQLite và thao tác đổi phòng được gọi qua API. Tiêu chí 1 được kiểm tra thêm qua danh sách lịch đang hoạt động. Tiêu chí 4 được xác nhận bằng `npm run show:bookings`.

| Tiêu chí | Dữ liệu chuẩn bị | Thao tác | Thấy gì | Đạt? |
|---|---|---|---|---|
| 1 | “Họp nhóm tuần”, Phòng Sen, 14/12, 09:00–10:00 | Đổi sang Phòng Trúc | API trả lịch mới với `roomName: Phòng Trúc`; danh sách lịch hoạt động có lịch này ở Phòng Trúc | Có |
| 2 | Lịch Nam ở Phòng Sen ngày 16/12, 09:00–10:00; Phòng Trúc có lịch đang hoạt động cùng giờ | Đổi sang Phòng Trúc | API trả 409 và báo phòng bận; lịch Nam vẫn ở Phòng Sen, chưa bị hủy | Có |
| 3 | Lịch Nam ở Phòng Sen ngày 17/12, 09:00–10:00; Phòng Mai chỉ có lịch đã hủy cùng giờ | Đổi sang Phòng Mai | Đổi thành công; lịch cũ được đánh dấu hủy và lịch mới hoạt động ở Phòng Mai | Có |
| 4 | Lịch kiểm tra ở Phòng Sen ngày 22/12, 10:00–11:00 | Đổi sang Phòng Trúc; chạy `npm run show:bookings` | Lệnh hiển thị dòng cũ ID 22 ở phòng 1 có `cancelled_at`, và dòng mới ID 25 ở phòng 2 có `cancelled_at: null`; ảnh `evidence/04_show_bookings_lich_cu_va_moi.png` | Có |
| 5 | Lịch Nam ở Phòng Sen ngày 23/12, 08:00–09:00; Phòng Trúc có lịch hoạt động bắt đầu lúc 09:00 | Đổi sang Phòng Trúc | Đổi thành công; giao diện hiển thị lịch 08:00–09:00 và lịch kế tiếp 09:00–10:00 đều ở Phòng Trúc; ảnh `evidence/05_doi_phong_khi_lich_lien_ke.png` | Có |

## Thay đổi và xác minh

API bỏ qua lịch đã hủy khi tìm xung đột; thao tác đổi phòng trong transaction, giữ dòng cũ đã hủy và thêm dòng mới. Giao diện thay lịch cũ bằng lịch mới trả về, kể cả khi ID thay đổi.

Đã chạy `node --check app\server\index.js`, `npm run build`, các kiểm tra API/SQLite cho cả năm tiêu chí và `npm run show:bookings` để kiểm tra lịch sử của tiêu chí 4.
