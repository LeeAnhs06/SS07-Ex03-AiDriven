# Spec: Giới hạn thời lượng một lịch

## Vấn đề
Có người giữ phòng cả ngày rồi chỉ dùng một tiếng. Riêng Phòng Mai thường dùng cho đào tạo nên cần thời lượng tối đa dài hơn các phòng họp thường.

## Phạm vi
- Làm:
  - **Phòng Mai**: mỗi lịch dài từ **15 phút đến 4 giờ** (240 phút).
  - **Các phòng còn lại** (Phòng Sen, Phòng Trúc): mỗi lịch dài từ **15 phút đến 2 giờ** (120 phút).
  - Áp dụng khi **đặt mới** và khi **đổi giờ**.
- Không làm: hạn mức theo người; tự động sửa hoặc hủy các lịch đã đặt trước đây.

## Hành vi
- Lịch quá ngắn (< 15 phút) hoặc quá dài (> giới hạn của phòng) thì không lưu, hiện lời báo nói rõ giới hạn của phòng đó (ví dụ: `"Phòng Mai cho phép đặt tối đa 4 giờ"` hoặc `"Mỗi lịch dài tối đa 2 giờ"`).
- Các lịch đã đặt trước đây được giữ nguyên, không đụng vào.

## Trường hợp biên (đã chốt bổ sung)
- Thời lượng tối thiểu của Phòng Mai vẫn là **15 phút** giống các phòng khác.
- Khi **đổi giờ** một lịch đã có (kể cả lịch cũ), khung giờ mới phải tuân theo giới hạn hiện hành của phòng đó; nếu vượt giới hạn thì máy chủ từ chối và **giữ nguyên lịch cũ**.

## Tiêu chí nghiệm thu
1. Đặt mới **Phòng Mai** 4 giờ (ví dụ `08:00-12:00`) thì thành công; đặt 4 giờ 1 phút (`08:00-12:01`) bị từ chối.
2. Đặt mới **Phòng Sen** / **Phòng Trúc** 2 giờ (`09:00-11:00`) thì thành công; đặt 2 giờ 1 phút (`09:00-11:01`) bị từ chối.
3. Đặt mới bất kỳ phòng nào `09:00-09:15` thì thành công; `09:00-09:14` bị từ chối.
4. Đổi giờ một lịch ở **Phòng Sen** thành 2 giờ 1 phút (ví dụ `09:00-11:01`) bị từ chối, **lịch cũ giữ nguyên**.
5. Đổi giờ một lịch ở **Phòng Mai** thành 4 giờ (`13:00-17:00`) thành công; đổi thành 4 giờ 1 phút (`13:00-17:01`) bị từ chối, **lịch cũ giữ nguyên**.
