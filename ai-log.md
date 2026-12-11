# Nhật ký giao việc — Session 05 Bài 04

## 1. Đối chiếu màn hình với `.agents/rules/conventions.md`

| STT | Điều cần kiểm | Đang thấy (trước sửa) | Phải là (`.agents/rules/conventions.md`) | Bằng chứng |
|---|---|---|---|---|
| 1 | Dạng ngày | `2026-12-14` (`YYYY-MM-DD`) | `"Thứ Hai, 14/12"` | `evidence/01-before.png`, `evidence/02-after.png` |
| 2 | Dạng giờ | `09:00 - 10:00` (dấu `-` kèm khoảng trắng) | `"09:00–10:00"` (en-dash `–`, không khoảng trắng) | `evidence/01-before.png`, `evidence/02-after.png` |
| 3 | Xác nhận hủy lịch | Bấm `"Hủy lịch"` bật hộp thoại `window.confirm('Bạn có muốn hủy lịch này?')` | Xác nhận ngay trên thẻ bằng nút `"Chắc chắn hủy"`, không dùng `confirm()` | `evidence/01-before.png`, `evidence/02-after.png` |
| 4 | Màu chính & bo góc, dạng thẻ | Màu `#b3121b`, nút bo góc `8px`, hiển thị bằng `.booking-card` (đã đúng) | Màu chính `#b3121b`, nút bo góc `8px`, hiển thị bằng thẻ | `evidence/02-after.png` |

## 2. Nguyên nhân file quy ước bị bỏ qua và cách sửa

- **Nguyên nhân:** File `.agents/rules/conventions.md` ban đầu **thiếu phần khai báo YAML frontmatter** (`trigger: always_on`) ở đầu file. Theo tài liệu Rules của Antigravity và Lesson 02, file trong `.agents/rules/*.md` không có frontmatter `trigger` sẽ bị bỏ qua âm thầm khi mở hội thoại mới (khác với `AGENTS.md` ở thư mục gốc vốn luôn được nạp).
- **Cách sửa:** Thêm khối YAML frontmatter ở đầu `.agents/rules/conventions.md`:
  ```yaml
  ---
  trigger: always_on
  ---
  ```
- **Lưu ý kiểm chứng:** Khi mở trực tiếp thư mục `ex04/app` làm workspace gốc trong Antigravity IDE, rule `always_on` trong `.agents/rules/conventions.md` sẽ tự động được nạp vào mọi hội thoại mới mà không cần nhắc lại.

## 3. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Kiểm tra vì sao `.agents/rules/conventions.md` trong `ex04/app` không được tự động nạp và bổ sung khai báo cần thiết theo tài liệu Rules của Antigravity. | Agent xác định file thiếu YAML frontmatter `trigger: always_on` ở đầu file và đã thêm khối `---\ntrigger: always_on\n---`. | Đọc lại `.agents/rules/conventions.md` và đối chiếu với tài liệu Antigravity Rules / Lesson 02. |
| 2 | Sửa màn "Lịch của tôi" trong `ex04/app` theo đúng quy ước dự án (không dán nội dung quy ước vào lời giao). | Agent cập nhật `src/MyBookings.jsx`: định dạng ngày `"Thứ Hai, 14/12"`, giờ `"09:00–10:00"`, bỏ `window.confirm()` và thay bằng nút xác nhận trên thẻ `"Chắc chắn hủy"` / `"Giữ lại"`. | Chạy `npm run build` (thành công), mở `http://localhost:5190` → `"Lịch của tôi"`, bấm `"Hủy lịch"` kiểm tra không hiện `confirm()` mà hiện nút `"Chắc chắn hủy"` màu `#b3121b` bo góc `8px`. |

## 4. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không phát hiện chỗ lệch sau khi sửa `.agents/rules/conventions.md` và `src/MyBookings.jsx`.
- Phát hiện bằng cách nào: Mở `http://localhost:5190` và bấm kiểm tra trực tiếp trên giao diện trước/sau khi sửa (`evidence/01-before.png`, `evidence/02-after.png`).
- Đã xử lý và kiểm lại ra sao: Cả 4 quy ước trong `.agents/rules/conventions.md` đều đã khớp trên màn `"Lịch của tôi"`.
