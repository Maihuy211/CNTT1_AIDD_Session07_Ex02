# Phân loại backlog & Thử nghiệm — Session 07 Bài 02

Tài liệu đầu vào: [docs/backlog.md](docs/backlog.md)
Quy tắc nghiệp vụ: **Cần spec khi có ít nhất hai cách làm hợp lý cho một tình huống và chọn sai thì khó sửa sau.**

---

## 1. Bảng phân loại đủ 8 việc trong `backlog.md`

| Việc | Cần spec? | Hai cách làm hợp lý (nếu cần) | Chọn sai thì hỏng gì |
|---|---|---|---|
| 1. Đổi chữ nút "Đặt phòng này" thành "Chọn phòng". | Không (ví dụ) | không có | sửa lại chữ là xong |
| 2. Cho đặt phòng hộ đồng nghiệp. | Có | (A) Chỉ thêm ô chọn/nhập tên người dùng phòng (`owner` là đồng nghiệp, người đặt không lưu riêng) — lịch chỉ hiện ở "Lịch của tôi" của đồng nghiệp; hoặc (B) Tách hai cột `booked_by` và `owner` để cả người đặt hộ lẫn đồng nghiệp đều thấy và có quyền đổi giờ/hủy lịch. | Thay đổi cấu trúc bảng `bookings`, mất dấu người thực sự đặt phòng khi xảy ra tranh chấp, hoặc cấp sai quyền sửa/hủy lịch của đồng nghiệp khác. |
| 3. Thêm lời nhắn "Đang lưu..." khi bấm Đặt phòng. | Không | không có | chỉ là trạng thái hiển thị tạm thời trên giao diện (loading state), không đụng dữ liệu hay API, chỉnh lại rất nhanh |
| 4. Không cho đặt phòng vào cuối tuần, trừ trường hợp đặc biệt. | Có | (A) Chặn cứng Thứ Bảy và Chủ Nhật với người dùng thường, chỉ tài khoản quản lý được đặt hoặc thêm ô nhập lý do để tự vượt qua; hoặc (B) Cho mọi người gửi yêu cầu đặt cuối tuần nhưng lưu ở trạng thái `pending` chờ quản lý duyệt, kèm chốt múi giờ kiểm tra và xử lý lịch cũ. | Sai quy trình phê duyệt, phát sinh cột trạng thái (`status`, `approval_reason`) khó chuyển đổi dữ liệu sau này, hoặc chặn oan cuộc họp khẩn / tạo kẽ hở lách luật. |
| 5. Sắp xếp phòng ở màn Phòng họp theo sức chứa tăng dần. | Không | không có | chỉ thay đổi thứ tự hiển thị đọc (read-only) ở màn Phòng họp, không sửa dữ liệu trong DB; nếu cần đổi tiêu chí phụ (ví dụ cùng sức chứa xếp theo tên) thì sửa lại trong vài dòng |
| 6. Tự hủy lịch nếu không ai đến. | Có | (A) Thêm nút "Check-in / Nhận phòng" trên web trong X phút đầu (ví dụ 15 phút), quá hạn thì tác vụ nền tự ghi `cancelled_at`; hoặc (B) Xác nhận qua email trước giờ họp / cảm biến phòng, gửi cảnh báo trước khi hủy sau 30 phút. | Hủy nhầm cuộc họp đang diễn ra khiến người khác đặt chồng phòng, mất phân biệt giữa người dùng tự hủy với hệ thống tự hủy (`cancel_reason`), và làm phức tạp cơ chế chạy nền (scheduler). |
| 7. Sửa lời báo "Thông tin chưa hợp lệ" thành câu nói rõ ô nào còn thiếu. | Không | không có | chỉ cải thiện thông báo lỗi kiểm tra đầu vào sẵn có (thiếu Phòng / Nội dung / Ngày / Giờ, hoặc giờ kết thúc <= giờ bắt đầu), không sửa bảng dữ liệu hay nghiệp vụ đặt phòng; muốn đổi câu chữ sửa lại ngay |
| 8. Ngừng sử dụng một phòng. | Có | (A) Đánh dấu phòng ngừng dùng (`deactivated_at` / `status`), ẩn khỏi màn Đặt phòng nhưng **giữ nguyên** các lịch đã đặt trước đó; hoặc (B) Đánh dấu ngừng dùng và **tự động hủy toàn bộ lịch đang hiệu lực** của phòng (hoặc chặn không cho ngừng phòng nếu vẫn còn lịch tương lai). | Xóa cứng phòng gây lỗi khóa ngoại làm hỏng lịch sử đặt phòng; hoặc âm thầm hủy/bỏ sót các cuộc họp sắp diễn ra khiến nhân viên đến phòng đóng cửa mà không hay biết; thiếu phân quyền & cơ chế mở lại phòng khi bảo trì xong. |

**Tổng hợp:** 4 việc **Không** cần spec (Việc 1, 3, 5, 7) và 4 việc **Có** cần spec (Việc 2, 4, 6, 8).

---

## 2. Thử nghiệm một việc ghi **Có** trên bản nháp (`Việc 8: Ngừng sử dụng một phòng`)

- **Môi trường thử:** Bản sao nháp tách rời của `starter-booking-app` (không đụng sản phẩm chính).
- **Lời giao một câu:** `"Ngừng sử dụng một phòng."`
- **Các quyết định agent đã tự chọn khi không có spec:**
  1. **Cơ sở dữ liệu (`server/db.js`)**: Tự thêm cột `deactivated_at TEXT` vào bảng `rooms` (hủy mềm phòng, không xóa dòng).
  2. **Cách xử lý lịch đã tồn tại (`server/index.js`)**: Tự chọn phương án **tự động hủy mềm toàn bộ lịch đang hiệu lực (`cancelled_at = now`) của phòng đó trong cùng transaction** ngay khi ngừng sử dụng phòng — thay vì giữ nguyên lịch cũ hay chặn không cho ngừng khi còn lịch. Khi bấm ngừng `Phòng Sen`, hệ thống lập tức hủy lịch `Họp nhóm tuần` của `Nam` và hiện thông báo *"Đã ngừng sử dụng Phòng Sen và hủy 1 lịch đặt phòng."*
  3. **Quyền hạn và khôi phục (`src/Rooms.jsx`)**: Tự đặt nút **"Ngừng sử dụng"** công khai ngay trên thẻ phòng ở màn hình **Phòng họp** cho mọi người dùng (không có phân quyền quản trị), và **không làm chức năng kích hoạt/mở lại phòng** nếu bấm nhầm hoặc phòng bảo trì xong.
  4. **Đổi giờ (`PATCH /api/bookings/:id/reschedule`)**: Tự chặn cả đổi giờ trên phòng đã ngừng (`409 Phòng đã ngừng sử dụng`).
- **Kết luận từ thử nghiệm:** Chỉ một câu giao việc ngắn đã khiến agent tự đưa ra nhiều quyết định dữ liệu và nghiệp vụ khó đảo ngược (đặc biệt là tự hủy hàng loạt lịch đã đặt và không có bước mở lại phòng). Không đưa thay đổi bản nháp này vào sản phẩm chính.
- **Bằng chứng chụp từ bản nháp:**
  - `evidence/01-draft-viec8-confirm.png` (hiện hộp xác nhận cảnh báo hủy lịch đang có ngay trên màn Phòng họp công khai)
  - `evidence/02-draft-viec8-after-deactivate.png` (phòng bị vô hiệu hóa không có nút mở lại và đã tự hủy 1 lịch đặt phòng)

---

## 3. Giao thẳng một việc ghi **Không** và giữ kết quả trong sản phẩm (`Việc 7`)

- **Việc đã chọn:** Việc 7 — *"Sửa lời báo 'Thông tin chưa hợp lệ' thành câu nói rõ ô nào còn thiếu."*
- **Thay đổi đã giữ trong sản phẩm (`server/index.js`, `src/BookingForm.jsx`):**
  - Tại `POST /api/bookings` và `PATCH /api/bookings/:id/reschedule`: tách kiểm tra từng trường bắt buộc (`Phòng`, `Người đặt`, `Nội dung`, `Ngày`, `Giờ bắt đầu`, `Giờ kết thúc`) để trả về đúng tên các ô còn thiếu dạng `"Vui lòng điền đầy đủ: <tên ô>"`; nếu đủ ô nhưng `endTime <= startTime` thì trả `"Giờ kết thúc phải sau giờ bắt đầu"`.
  - Tại `src/BookingForm.jsx`: gửi kèm `headers: {'content-type': 'application/json'}`, trim `title`, và hiển thị lỗi bằng class `.error-text` (màu đỏ `#b3121b` đúng quy ước `AGENTS.md`).
- **Kết quả bấm thử trực tiếp tại `http://localhost:5190`:**
  1. Bỏ trống ô `Nội dung`, bấm `Đặt phòng` → hiển thị rõ `"Vui lòng điền đầy đủ: Nội dung"` (`evidence/03-viec7-missing-title.png`).
  2. Nhập `Nội dung` nhưng chọn `Từ 11:00` → `Đến 10:00`, bấm `Đặt phòng` → hiển thị rõ `"Giờ kết thúc phải sau giờ bắt đầu"` (`evidence/04-viec7-invalid-time.png`).
  3. Sửa lại `Từ 10:00` → `Đến 11:00`, bấm `Đặt phòng` → hiển thị `"Đã đặt phòng"` (`evidence/05-viec7-booking-success.png`) và lịch mới `Họp kiểm thử bài 02` xuất hiện ngay ở màn **Lịch của tôi** (`evidence/06-viec7-my-bookings.png`).

---

## 4. Ba dòng câu hỏi để nhóm quyết định có viết spec hay không

1. Việc này có từ hai cách hiểu hoặc hai hướng xử lý nghiệp vụ hợp lý trở lên mà người làm dễ tự đoán khác nhau không?
2. Nếu agent chọn sai hướng ngay từ đầu, việc sửa lại có làm thay đổi cấu trúc bảng dữ liệu, hợp đồng API hoặc làm mất/sai lệch lịch đặt phòng đang có của người dùng không?
3. Nếu cả hai câu trên đều là **Có** thì bắt buộc viết và chốt spec trước khi giao code; nếu chỉ là đổi chữ, trạng thái hiển thị hoặc kiểm tra đầu vào dễ sửa ngay thì giao thẳng và kiểm thử luôn.
