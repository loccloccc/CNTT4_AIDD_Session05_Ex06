# NHẬT KÝ GIAO VIỆC

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Yêu cầu hoàn thiện chức năng đổi lịch đặt phòng theo `handoff.md`. Khi đổi lịch, không được sửa trực tiếp booking cũ mà phải giữ nguyên dữ liệu cũ, đánh dấu `cancelled_at`, sau đó tạo booking mới với ID mới và giờ mới. Nếu giờ mới bị trùng với booking đang hoạt động trong cùng phòng và cùng ngày thì phải từ chối. Việc hủy booking cũ và tạo booking mới phải được thực hiện trong một transaction để đảm bảo tính nguyên tử. Không thay đổi các chức năng không liên quan. | Agent kiểm tra các file liên quan, sửa `server/index.js` để sử dụng SQLite transaction, hủy booking cũ và tạo booking mới. Sau đó sửa `src/MyBookings.jsx` để xóa booking cũ khỏi danh sách hiển thị và thêm booking mới. Không cần sửa `server/db.js`. | Chạy `npm run show:bookings` để kiểm tra dữ liệu thực tế trong SQLite. Quan sát thấy booking cũ có `cancelled_at` khác `null`, booking mới có ID mới và `cancelled_at = null`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì:** Ban đầu chức năng đổi lịch trong code cũ cập nhật trực tiếp `start_time` và `end_time` của booking hiện tại. Cách làm này không đáp ứng yêu cầu giữ lại lịch sử booking cũ. Ngoài ra, frontend ban đầu thay thế booking cũ bằng booking mới trong danh sách thay vì loại bỏ booking cũ và thêm booking mới.

- **Phát hiện bằng cách nào:** Đọc code trong `server/index.js` và `src/MyBookings.jsx`, sau đó chạy `npm run show:bookings` để kiểm tra dữ liệu thực tế trong database.

- **Đã xử lý và kiểm lại ra sao:** Sửa API đổi lịch bằng transaction gồm các thao tác kiểm tra trùng giờ, đánh dấu booking cũ đã hủy và thêm booking mới. Sửa frontend để loại bỏ booking cũ theo ID và thêm booking mới vào danh sách. Chạy lại ứng dụng và kiểm tra database, thấy booking ID 1 đã bị hủy, booking ID 4 được tạo mới với giờ 11:00–14:00. Các booking khác vẫn được giữ nguyên.

**Kết quả:** Đã kiểm tra thành công trường hợp đổi lịch và xác nhận dữ liệu database đáp ứng yêu cầu lưu lịch sử. Trường hợp đổi lịch bị trùng giờ chưa được kiểm thử hoàn tất.