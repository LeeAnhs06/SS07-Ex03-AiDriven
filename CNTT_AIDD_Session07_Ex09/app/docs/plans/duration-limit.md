# Plan: Giới hạn thời lượng (Cập nhật theo yêu cầu mới)

| Task | File sẽ sửa | Kết quả mong đợi | Cách kiểm |
|---|---|---|---|
| 1 | `server/duration.js` | `checkDuration(startTime, endTime, roomName)` áp dụng tối đa 240 phút (4 giờ) cho `Phòng Mai` và 120 phút (2 giờ) cho các phòng còn lại; giữ tối thiểu 15 phút; trả về lời báo rõ giới hạn | Gọi hàm với 14, 15, 120, 121 phút (Phòng Sen) và 240, 241 phút (Phòng Mai) |
| 2 | `server/index.js` | `POST /api/bookings` tra phòng theo `roomId` và kiểm `checkDuration`; **sửa lỗi ở bước 1** tại `PATCH /api/bookings/:id/reschedule` để cũng kiểm `checkDuration` theo phòng của lịch trước khi cập nhật | Đặt mới Phòng Mai 4 giờ -> 201; đổi giờ Phòng Sen 2 giờ 1 phút -> 400 và lịch cũ giữ nguyên |
| 3 | không sửa | Build sạch không lỗi | `npm run build` |
