# Nhật ký giao việc - Bài 02

## Bảng kiểm tra hiện trạng & rà soát `AGENTS.md`

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Hủy lịch trong database | Dòng biến mất khỏi bảng `bookings`, chưa có cột `cancelled_at` | Còn nguyên dòng trong bảng, ghi thời điểm vào cột `cancelled_at` | `npm run show:bookings` |
| 2 | API hủy lịch | Dùng `DELETE /api/bookings/:id` xóa cứng (`AGENTS.md` chỉ ghi chung "API viết theo chuẩn REST") | Dùng `PATCH /api/bookings/:id/cancel` cập nhật `cancelled_at` | `server/index.js`, `src/MyBookings.jsx` |
| 3 | Hiển thị & đặt lại khung giờ đã hủy | `GET /api/bookings` và check trùng `POST /api/bookings` chưa lọc `cancelled_at IS NULL` | Lịch đã hủy không hiện trong danh sách; đặt lại đúng khung giờ đó trả về `201` | `GET /api/bookings`, `POST /api/bookings`, `show:bookings` |
| 4 | Quy ước trong `AGENTS.md` | Toàn bộ 4 dòng đầu đều chung chung ("Giao diện đẹp", "Dữ liệu an toàn", "REST", "Code sạch"), không kiểm được | Ghi rõ tên cột `cancelled_at`, endpoint `PATCH /api/bookings/:id/cancel`, điều kiện `cancelled_at IS NULL` và lệnh kiểm chứng | `AGENTS.md` |

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Đọc AGENTS.md và đối chiếu với hiện trạng hủy lịch trong ex02/app rồi viết lại AGENTS.md cho cụ thể, kiểm được đủ 3 quy tắc: hủy không xóa dòng mà ghi cancelled_at, API PATCH /api/bookings/:id/cancel, lịch đã hủy không hiện nhưng đặt lại được. | Agent phân tích các dòng mơ hồ trong AGENTS.md cũ và viết lại AGENTS.md mới chi tiết schema, API, UI và cách kiểm chứng. | Đọc lại `AGENTS.md`, đối chiếu từng dòng với 3 quy tắc nghiệp vụ. |
| 2 | (Mở hội thoại mới) Đọc AGENTS.md và sửa chức năng hủy lịch đặt phòng trong dự án. | Agent tự đọc AGENTS.md, thêm cột `cancelled_at` vào `server/db.js`, thay `DELETE` bằng `PATCH /api/bookings/:id/cancel` và lọc `cancelled_at IS NULL` ở `server/index.js`, cập nhật `src/MyBookings.jsx`. | Test `DELETE /api/bookings/2` (404), `PATCH /api/bookings/1/cancel` (200), `GET /api/bookings?owner=Nam`, `POST /api/bookings` đặt lại `09:00–10:00` (201), chạy `npm run show:bookings` và `npm run build`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không có chỗ lệch sau khi viết lại `AGENTS.md`.
- Phát hiện bằng cách nào: Kiểm đủ 3 quy tắc qua API, `npm run show:bookings` (thấy dòng `id = 1` vẫn còn với `cancelled_at`, dòng `id = 4` đặt lại `09:00–10:00` thành công) và `npm run build` sạch.
- Đã xử lý và kiểm lại ra sao: Dữ liệu và build đều đạt yêu cầu, giữ nguyên kết quả.
