# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Refactor `server/index.js` trong `ex06/app`: tách phần đọc dữ liệu JSON gửi lên đang bị lặp ở 3 route (`POST /api/bookings`, `PATCH/POST /api/bookings/:id/cancel`, `PATCH /api/bookings/:id/reschedule`) thành hàm dùng chung `readJsonBody`. Quy tắc bắt buộc: không đổi hành vi (giữ nguyên cách xử lý dữ liệu trống khác nhau ở 3 route: `POST /api/bookings` trả `400 {"error":"Dữ liệu không hợp lệ"}`, `/cancel` coi như `scope = 'single'`, `/reschedule` coi như `{}` để trả `400 {"error":"Giờ kết thúc phải sau giờ bắt đầu"}`); không sửa file test, không thêm tính năng, không sửa lỗi khác. | Thêm hàm `readJsonBody(request, {allowEmpty = false} = {})` ở `server/index.js:40-49` và thay đúng 3 đoạn lặp: `POST /api/bookings` dùng `allowEmpty: false`, `/cancel` và `/reschedule` dùng `allowEmpty: true`. Commit riêng `c649075` (`1 file changed, 21 insertions(+), 23 deletions(-)`). | 1) Chạy baseline trước khi sửa: `npm test` (27/27 pass, lưu tại `evidence/test-before.txt`) và `node scripts/capture-responses.js before.txt`. 2) Sau khi sửa: `npm test` (27/27 pass, lưu tại `evidence/test-after.txt`), `node scripts/capture-responses.js after.txt`. 3) Chạy `git diff --no-index before.txt after.txt` → rỗng, `DIFF_EXIT=0` (`evidence/diff-before-after.txt`). 4) Kiểm `git show --stat c649075` và `git diff 94c2c0c -- tests/` (rỗng). |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

Không thấy chỗ lệch. Đã kiểm các mục sau và thấy:
- `git diff --no-index before.txt after.txt`: **0 dòng khác biệt** (`DIFF_EXIT=0`) trên toàn bộ 15 request trong `scripts/capture-responses.js`, bao gồm cả body rỗng `""`, JSON lỗi `"{bad"`, `"null"` ở cả 3 đường đặt (`POST /api/bookings`), hủy (`PATCH/POST /api/bookings/:id/cancel`) và đổi giờ (`PATCH /api/bookings/:id/reschedule`).
- `npm test`: **27/27 test pass** trước và sau refactor (`evidence/test-before.txt` và `evidence/test-after.txt`).
- `git show --stat c649075`: chỉ sửa duy nhất `server/index.js` (`+21/-23` dòng), không sửa tệp test nào, không thêm tính năng, không tiện tay sửa lỗi khác.
- `package-lock.json` có diff +3 dòng `"engines"` do `npm install` lúc khởi tạo môi trường (ngoài commit refactor `c649075`).
