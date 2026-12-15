# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 (Thử nghiệm bản nháp — Việc 8 ghi Có) | `Ngừng sử dụng một phòng.` (giao trên bản sao nháp tách rời của `starter-booking-app`, không kèm spec) | Agent sửa 5 tệp (`server/db.js`, `server/index.js`, `src/Rooms.jsx`, `src/BookingForm.jsx`, `src/styles.css`): tự thêm cột `deactivated_at` vào bảng `rooms`, thêm `PATCH /api/rooms/:id/deactivate` **tự động hủy mềm toàn bộ lịch đang hiệu lực (`cancelled_at = now`)** của phòng trong cùng transaction, đặt nút "Ngừng sử dụng" công khai trên màn Phòng họp cho mọi người dùng và không làm chức năng mở lại phòng. | Đọc toàn bộ `git diff` của bản nháp, chạy thử bản nháp tại `http://localhost:5190`, bấm ngừng `Phòng Sen` thấy hệ thống tự hủy lịch `Họp nhóm tuần` của `Nam` và không thể khôi phục phòng. Chụp ảnh lưu `evidence/01-draft-viec8-confirm.png` và `evidence/02-draft-viec8-after-deactivate.png`, sau đó giữ nguyên sản phẩm chính không trộn bản nháp vào. |
| 2 (Sản phẩm chính — Việc 7 ghi Không) | `Sửa lời báo "Thông tin chưa hợp lệ" trong server/index.js và src/BookingForm.jsx thành câu tiếng Việt nói rõ ô nào còn thiếu (Phòng, Người đặt, Nội dung, Ngày, Giờ bắt đầu, Giờ kết thúc) hoặc báo rõ "Giờ kết thúc phải sau giờ bắt đầu" khi giờ không hợp lệ; không thay đổi cấu trúc cơ sở dữ liệu hay các màn khác.` | Agent cập nhật `POST /api/bookings` và `PATCH /api/bookings/:id/reschedule` trong `server/index.js` để thu thập danh sách `missingFields` và trả về câu báo rõ tên từng ô thiếu hoặc lỗi khoảng giờ; cập nhật `src/BookingForm.jsx` gửi header JSON, trim nội dung và tô đỏ thông báo lỗi bằng `.error-text`. | Chạy `npm run build` (thành công), khởi chạy `npm run server` + `npm run dev` tại `http://localhost:5190` và bấm thử trực tiếp 3 tình huống: (1) bỏ trống Nội dung → hiện `"Vui lòng điền đầy đủ: Nội dung"`; (2) `Từ 11:00` đến `10:00` → hiện `"Giờ kết thúc phải sau giờ bắt đầu"`; (3) điền hợp lệ `10:00–11:00` → hiện `"Đã đặt phòng"` và xuất hiện trong "Lịch của tôi". Chụp 4 ảnh lưu `evidence/03` đến `06`. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Chọn việc ghi **Có** để thử nghiệm trên bản nháp | Việc 8 (*"Ngừng sử dụng một phòng"*) | Có nhiều cách xử lý rất khác nhau với các lịch đã đặt sẵn (giữ nguyên, tự hủy, hay chặn không cho ngừng) và ảnh hưởng trực tiếp tới schema `rooms` lẫn lịch sử `bookings`, minh họa rõ rủi ro khi giao thẳng không có spec. |
| Chọn việc ghi **Không** để làm trực tiếp và giữ trong sản phẩm | Việc 7 (*"Sửa lời báo 'Thông tin chưa hợp lệ' thành câu nói rõ ô nào còn thiếu"*) | Phạm vi gọn, không đổi cấu trúc bảng dữ liệu hay quy tắc nghiệp vụ, kiểm thử trực quan ngay trên màn Đặt phòng với nhiều ca lỗi rõ ràng và không trùng với dòng mẫu (Việc 1). |
| Xử lý kết quả bản nháp của Việc 8 | Ghi nhận bằng chứng diff + ảnh chụp vào báo cáo và **không** gộp vào sản phẩm chính | Đúng yêu cầu đề bài (thử trên bản nháp, chỉ giữ kết quả việc ghi Không trong sản phẩm) và tránh đưa các quyết định chưa được nhóm chốt (như tự động hủy toàn bộ lịch họp) vào app chính. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- **Lệch gì**: Ở lần giao một câu cho **Việc 8** trên bản nháp (*"Ngừng sử dụng một phòng."*), vì không có spec nên agent đã tự đoán ít nhất 3 quyết định nghiệp vụ rủi ro cao: (1) **tự động hủy mềm toàn bộ lịch đang hiệu lực** của phòng bị ngừng mà không giữ nguyên hay chặn ngừng khi còn lịch; (2) đặt nút **"Ngừng sử dụng"** ngay trên màn Phòng họp cho bất kỳ người dùng nào bấm (không phân quyền); (3) **không có cách mở lại phòng** nếu bấm nhầm hoặc phòng chỉ bảo trì tạm thời.
- **Phát hiện bằng cách nào**: Đọc diff ở `server/index.js` và `src/Rooms.jsx` rồi chạy trực tiếp bản nháp tại `http://localhost:5190`, bấm ngừng `Phòng Sen` thì thấy ngay thông báo *"Đã ngừng sử dụng Phòng Sen và hủy 1 lịch đặt phòng."* và thẻ phòng bị khóa cứng.
- **Đã xử lý và kiểm lại ra sao**: Không đưa mã nguồn bản nháp vào sản phẩm chính; ghi nhận đầy đủ làm minh chứng cho việc **Việc 8 bắt buộc phải viết spec trước**. Với sản phẩm chính, chỉ triển khai **Việc 7** (ghi Không), kiểm tra kỹ trên trình duyệt cả ca thiếu ô, ca sai giờ và ca đặt thành công (`evidence/03`–`06`), đảm bảo 3 màn cũ chạy ổn định và `npm run build` không lỗi.
