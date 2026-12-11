# BÀN GIAO DỰ ÁN – CHỨC NĂNG ĐỔI GIỜ ĐẶT PHÒNG

## 1. Mục tiêu

Hoàn thiện chức năng đổi giờ đặt phòng họp.

Khi người dùng muốn đổi giờ một booking đã tồn tại, hệ thống phải bảo toàn lịch sử đặt phòng. Không được chỉnh sửa trực tiếp thời gian của booking cũ.

## 2. Trạng thái hiện tại

### Đã hoàn thành
- Dự án React + Vite và Node.js đã chạy được.
- Database SQLite đã được khởi tạo.
- Giao diện hiển thị danh sách booking.
- Người dùng có thể mở chức năng đổi giờ.
- Giao diện gửi yêu cầu đổi giờ đến API.
- API hiện tại trả về thành công khi đổi giờ hợp lệ.
- Lệnh `npm run show:bookings` dùng để kiểm tra dữ liệu thực tế trong database.

### Chưa hoàn thành
- Chức năng đổi giờ hiện đang cập nhật trực tiếp `start_time` và `end_time` của booking cũ.
- Chưa giữ được lịch sử thời gian đặt phòng ban đầu.
- Chưa thực hiện đúng quy trình hủy booking cũ và tạo booking mới.
- Cần kiểm tra lại cách frontend cập nhật danh sách sau khi đổi giờ.

## 3. Quyết định nghiệp vụ đã thống nhất

Theo yêu cầu của chị Linh:

**Đổi giờ không có nghĩa là sửa booking cũ.**

Khi đổi giờ thành công, hệ thống phải thực hiện:

1. Giữ nguyên thông tin booking cũ, bao gồm ngày, giờ bắt đầu, giờ kết thúc, phòng và các thông tin liên quan.
2. Cập nhật `cancelled_at` của booking cũ để đánh dấu booking đã bị hủy.
3. Tạo một booking mới với ID mới.
4. Booking mới kế thừa thông tin cần thiết từ booking cũ, nhưng sử dụng giờ bắt đầu và giờ kết thúc mới.
5. Booking mới phải có `cancelled_at = null`.
6. Nếu giờ mới bị trùng với một booking đang hoạt động trong cùng phòng và cùng ngày, từ chối yêu cầu đổi giờ.
7. Nếu đổi giờ thất bại, không được hủy booking cũ hoặc tạo booking mới.

Phải bảo đảm thao tác hủy booking cũ và tạo booking mới được thực hiện an toàn, tránh trường hợp chỉ thực hiện thành công một phần.

## 4. Kết quả kiểm thử hiện tại

Dữ liệu ban đầu có 3 booking:

| ID | Phòng | Ngày | Giờ |
|---|---|---|---|
| 1 | 1 | 2026-12-14 | 09:00–10:00 |
| 2 | 3 | 2026-12-15 | 14:00–15:30 |
| 3 | 2 | 2026-12-14 | 13:30–14:30 |

Đã thử đổi booking ID 1 từ `09:00–10:00` thành `10:00–11:00`.

Kết quả:
- Giao diện thông báo lưu thành công.
- Tổng số dòng trong database vẫn là 3.
- Booking ID 1 bị cập nhật trực tiếp thành `10:00–11:00`.
- `cancelled_at` của booking ID 1 vẫn là `null`.

**Kết luận:** Chức năng hiện tại chưa đáp ứng quyết định nghiệp vụ. Lịch sử giờ đặt phòng cũ đã bị mất.

## 5. Các file cần kiểm tra và có thể cần chỉnh sửa

- `server/index.js`: API `PATCH /api/bookings/:id/reschedule` hiện đang cập nhật trực tiếp booking cũ. Cần sửa thành quy trình hủy booking cũ và tạo booking mới.
- `src/MyBookings.jsx`: Hàm `saveTimeChange` đang cập nhật booking trong danh sách bằng dữ liệu trả về từ API. Cần điều chỉnh để giao diện hiển thị booking mới và không tiếp tục hiển thị booking đã hủy.
- `server/db.js`: Kiểm tra cấu trúc bảng và các trường hiện có. Không tự ý thay đổi cấu trúc database nếu không cần thiết.
- Các file khác chỉ chỉnh sửa khi thực sự cần thiết cho chức năng đổi giờ.

## 6. Công việc tiếp theo

1. Đọc và hiểu cấu trúc hiện tại của dự án.
2. Kiểm tra API đổi giờ và cách frontend gọi API.
3. Sửa API để thực hiện đúng quy trình hủy booking cũ, tạo booking mới.
4. Bảo đảm kiểm tra trùng lịch trước khi thực hiện thay đổi.
5. Bảo đảm thao tác cập nhật database có tính nguyên tử (transaction).
6. Điều chỉnh frontend để hiển thị đúng booking mới sau khi đổi giờ.
7. Chạy build và kiểm tra lỗi.
8. Thực hiện kiểm thử đổi giờ thành công và đổi giờ bị trùng.

## 7. Hướng dẫn kiểm thử

### Kiểm thử 1: Đổi giờ thành công

1. Chạy server bằng `npm run server`.
2. Chạy giao diện bằng `npm run dev`.
3. Kiểm tra dữ liệu ban đầu bằng `npm run show:bookings`.
4. Đổi giờ một booking sang khung giờ hợp lệ, không bị trùng.
5. Chạy lại `npm run show:bookings`.

Kết quả mong đợi:
- Tổng số dòng tăng thêm 1.
- Booking cũ vẫn giữ nguyên giờ ban đầu.
- Booking cũ có `cancelled_at` khác `null`.
- Có booking mới với ID mới.
- Booking mới có giờ vừa chọn và `cancelled_at = null`.
- Giao diện hiển thị booking mới, không hiển thị booking cũ đã hủy.

### Kiểm thử 2: Đổi sang giờ bị trùng

1. Chuẩn bị hai booking đang hoạt động trong cùng phòng và cùng ngày.
2. Thử đổi giờ một booking sao cho khoảng thời gian mới bị chồng lấn với booking còn lại.
3. Quan sát thông báo trên giao diện.
4. Chạy lại `npm run show:bookings`.

Kết quả mong đợi:
- Hệ thống từ chối đổi giờ và thông báo giờ bị trùng.
- Booking cũ vẫn còn hoạt động (`cancelled_at = null`).
- Không tạo thêm booking mới.
- Tổng số dòng trong database không thay đổi.

## 8. Yêu cầu khi tiếp tục thực hiện

- Ưu tiên tuân thủ các quyết định nghiệp vụ trong tài liệu này.
- Không làm mất lịch sử booking.
- Không sửa các chức năng không liên quan.
- Không chỉ kiểm tra giao diện; phải kiểm tra dữ liệu thực tế trong SQLite bằng `npm run show:bookings`.
- Sau khi hoàn thành, báo rõ các file đã thay đổi, logic đã sửa và kết quả kiểm thử từng trường hợp.
