# Nhật ký giao việc - Ex09

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | "Kiểm tra `server/duration.js` và `server/index.js` đối chiếu với 3 tiêu chí trong `docs/specs/duration-limit.md`." | Agent phát hiện `PATCH /api/bookings/:id/reschedule` thiếu lệnh gọi `checkDuration`, làm tiêu chí 3 không đạt. | Đọc trực tiếp `server/index.js` dòng 69-115 xác nhận không có gọi `checkDuration`. |
| 2 | "Cập nhật `docs/specs/duration-limit.md` theo `docs/change-request.md`, bổ sung quy tắc đổi giờ lịch cũ và thời lượng tối thiểu Phòng Mai. Sau đó lập lại `docs/plans/duration-limit.md` có cả việc sửa lỗi ở bước 1." | Agent cập nhật xong spec mới và plan mới theo đúng thứ tự. | Đọc lại spec và plan để xác nhận đủ yêu cầu và không còn chỗ bỏ ngỏ. |
| 3 | "Thực hiện theo plan: sửa `server/duration.js` và `server/index.js`, rồi kiểm thử đặt mới Phòng Mai 4 giờ, Phòng Mai 4 giờ 1 phút, và đổi giờ Phòng Sen 2 giờ 1 phút." | Agent sửa `duration.js` và `index.js`, chạy server và gọi API kiểm thử tất cả kịch bản. | Xem kết quả API thực tế: Phòng Mai 4h -> `{"ok":true}`, Phòng Mai 4h01 -> `400`, Phòng Sen đổi giờ 2h01 -> `400` và lịch cũ #1 (`09:00-10:00`) còn nguyên. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Đổi giờ của lịch đã đặt từ trước | Khung giờ mới sau khi đổi phải tuân theo giới hạn hiện hành của phòng; nếu vượt thì từ chối và giữ lịch cũ. | Đảm bảo không ai lách luật bằng cách đổi giờ, đồng thời không làm mất lịch cũ đã đặt. |
| Thời lượng tối thiểu của Phòng Mai | Giữ 15 phút như các phòng khác. | Tin nhắn chị Linh chỉ đổi mức tối đa (4 tiếng), không đổi mức tối thiểu. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- **Lệch gì:** Bản code ban đầu của dự án thiếu bước kiểm tra `checkDuration` trong endpoint `PATCH /api/bookings/:id/reschedule` dù plan cũ đã ghi "đặt mới và đổi giờ đều kiểm".
- **Phát hiện bằng cách nào:** Kiểm tra bản hiện tại theo 3 tiêu chí của spec cũ trước khi áp dụng yêu cầu đổi giữa chừng.
- **Đã xử lý và kiểm lại ra sao:** Đưa việc sửa lỗi `reschedule` vào plan mới, sửa `server/index.js` để tra tên phòng và gọi `checkDuration` cho cả `POST` và `PATCH /reschedule`, sau đó test trực tiếp với Phòng Sen 2 giờ 1 phút và xác nhận máy chủ từ chối, lịch cũ còn nguyên.
