# Quy ước dự án

## 1. Cấu trúc dữ liệu (`server/db.js`)
- Bảng `bookings` phải có cột `cancelled_at TEXT` (mặc định `NULL` khi mới đặt).
- Nếu tệp `server/data.db` đã tồn tại từ trước và thiếu cột `cancelled_at`, khi khởi động phải tự bổ sung bằng `ALTER TABLE bookings ADD COLUMN cancelled_at TEXT`.

## 2. Quy tắc hủy lịch và đặt lại khung giờ (`server/index.js`)
- **Không xóa dòng dữ liệu (soft delete):** Hủy lịch tuyệt đối không dùng `DELETE FROM bookings`. Phải giữ nguyên dòng trong bảng `bookings` và ghi thời điểm hủy dạng ISO (`new Date().toISOString()`) vào cột `cancelled_at`.
- **API hủy lịch:** Dùng endpoint `PATCH /api/bookings/:id/cancel` (không dùng `DELETE /api/bookings/:id`). Chỉ cập nhật khi `id` tồn tại và `cancelled_at IS NULL`; nếu không có dòng nào được cập nhật (`changes === 0`), trả về `404` với JSON `{error: 'Không tìm thấy'}`; nếu thành công, trả về `200` với JSON `{ok: true}`.
- **Danh sách lịch (`GET /api/bookings`):** Chỉ trả về các lịch đang hiệu lực (`WHERE b.cancelled_at IS NULL`), hỗ trợ lọc theo query `owner` nếu có và sắp xếp tăng dần theo `date`, `start_time`.
- **Đặt lại khung giờ đã hủy (`POST /api/bookings`):** Khi kiểm tra trùng giờ (`room_id`, `date`, `start_time < endTime AND end_time > startTime`), chỉ xét các lịch chưa hủy (`cancelled_at IS NULL`), để khung giờ của lịch đã hủy có thể đặt lại bình thường (trả về `201 {ok: true}`). Nếu trùng với lịch đang hiệu lực, trả về `409 {error: 'Phòng đã có người đặt trong giờ này'}`.

## 3. Giao diện và xác minh (`src/MyBookings.jsx`, `server/show-bookings.js`)
- Ở `src/MyBookings.jsx`, khi người dùng xác nhận "Chắc chắn hủy", gọi `PATCH /api/bookings/${id}/cancel`, sau đó loại bỏ lịch vừa hủy khỏi state hiển thị trên màn hình.
- Lệnh `npm run show:bookings` phải truy vấn toàn bộ bảng `bookings` (bao gồm cả dòng có `cancelled_at`) để đối chiếu và kiểm tra dữ liệu thực tế trong SQLite.
- Sau khi sửa code, kiểm tra build sạch bằng `npm run build` và xác minh đủ 3 điều kiện: dòng bị hủy vẫn còn trong DB với `cancelled_at` khác `NULL`, `GET /api/bookings` không còn trả về lịch đã hủy, và đặt lại đúng khung giờ đó thành công.
