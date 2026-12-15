# PTIT_CNTT1_AIDD_Session07_Ex02 — Việc nào cần viết spec

## Cấu trúc thư mục nộp bài
- `phan-loai-backlog.md`: Bảng phân loại đủ 8 việc trong `docs/backlog.md`, ghi chép thử nghiệm Việc 8 (ghi **Có**) trên bản nháp, kết quả giao thẳng Việc 7 (ghi **Không**) giữ trong sản phẩm, và 3 dòng câu hỏi quyết định viết spec.
- `docs/backlog.md`: Tài liệu đầu vào gốc.
- `server/`, `src/`, `package.json`, `AGENTS.md`: Sản phẩm `starter-booking-app` đã tích hợp và giữ lại kết quả **Việc 7** (*Sửa lời báo "Thông tin chưa hợp lệ" thành câu nói rõ ô nào còn thiếu*).
- `ai-log.md`: Nhật ký giao việc theo đúng mẫu `templates/ai-log.md`.
- `evidence/`: 6 ảnh chụp thực tế gồm 2 ảnh thử nghiệm bản nháp Việc 8 và 4 ảnh kiểm thử trực tiếp Việc 7 trên web (`http://localhost:5190`).

## Chạy kiểm thử nhanh
```powershell
npm install
npm run server
npm run dev
```
Mở `http://localhost:5190` → tab **Đặt phòng** để kiểm thử trực tiếp lời báo lỗi chi tiết theo từng ô thiếu và khung giờ không hợp lệ.
