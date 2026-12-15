# Kết quả Bài tập Ex09: Yêu cầu đổi giữa chừng

## 1. Kiểm tra bản hiện tại theo 3 tiêu chí của spec cũ

| STT | Tiêu chí spec cũ | Kết quả | Ghi chú |
|---|---|---|---|
| 1 | Đặt `09:00-11:00` thành công; đặt `09:00-11:01` bị từ chối | **Đạt** | `POST /api/bookings` có gọi `checkDuration(startTime, endTime)`. |
| 2 | Đặt `09:00-09:15` thành công; đặt `09:00-09:14` bị từ chối | **Đạt** | `checkDuration` chặn `< 15` phút. |
| 3 | Đổi giờ một lịch thành `08:00-12:00` bị từ chối, lịch cũ giữ nguyên | **KHÔNG ĐẠT** | Endpoint `PATCH /api/bookings/:id/reschedule` trong `server/index.js` **quên gọi `checkDuration`**, nên vẫn cho phép đổi giờ thành 4 tiếng. |

---

## 2. Sửa spec theo tin nhắn mới (`docs/change-request.md`) và chốt trường hợp bổ sung

- Đã cập nhật `app/docs/specs/duration-limit.md`:
  - **Phòng Mai**: tối thiểu 15 phút, tối đa **4 giờ** (240 phút).
  - **Phòng Sen, Phòng Trúc**: tối thiểu 15 phút, tối đa **2 giờ** (120 phút).
  - Áp dụng cho cả **đặt mới** và **đổi giờ**; giữ nguyên các lịch đã đặt trước đây.
- **Trường hợp tin nhắn chưa nói đã chốt thêm:**
  1. **Đổi giờ của lịch dài đã có sẵn:** Khi người dùng chủ động đổi giờ một lịch cũ, khung giờ mới phải tuân theo giới hạn hiện hành của phòng đó (Phòng Mai tối đa 4 giờ, các phòng khác tối đa 2 giờ); nếu vượt giới hạn thì từ chối và giữ nguyên lịch cũ.
  2. **Thời lượng tối thiểu của Phòng Mai:** Vẫn giữ tối thiểu 15 phút như các phòng khác.

---

## 3. Lập lại plan (`app/docs/plans/duration-limit.md`)

- Task 1: Sửa `server/duration.js` nhận thêm `roomName` để áp dụng 240 phút cho `Phòng Mai` và 120 phút cho các phòng còn lại.
- Task 2: Sửa `server/index.js` ở cả `POST /api/bookings` và **sửa lỗi ở bước 1** tại `PATCH /api/bookings/:id/reschedule` để tra tên phòng và gọi `checkDuration(startTime, endTime, roomName)`.
- Task 3: Kiểm thử API theo spec mới và kiểm tra build.

---

## 4. Kết quả kiểm thử theo spec mới

| Phòng | Thao tác | Thời lượng | Phải thấy | Thấy |
|---|---|---|---|---|
| Phòng Mai | đặt mới (`08:00-12:00`) | 4 giờ | thành công | **Thành công** (`201 {"ok":true}`) |
| Phòng Sen | đổi giờ lịch #1 (`09:00-11:01`) | 2 giờ 1 phút | từ chối, lịch cũ còn | **Bị từ chối** (`400 {"error":"Mỗi lịch dài tối đa 2 giờ"}`), lịch cũ #1 (`09:00-10:00`) còn nguyên |
| Phòng Mai (kiểm thêm) | đặt mới (`13:00-17:01`) | 4 giờ 1 phút | từ chối | **Bị từ chối** (`400 {"error":"Phòng Mai cho phép đặt tối đa 4 giờ"}`) |
