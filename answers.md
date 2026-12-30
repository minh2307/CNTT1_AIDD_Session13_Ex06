# Tổng hợp kết quả Bài 06 (Session 13)

## 1. Phạm vi refactor

Tách 3 đoạn đọc stream và parse JSON bị lặp trong `server/index.js` thành hàm dùng chung `readJsonBody(request, {allowEmpty = false} = {})` (`server/index.js:40-49`), **không đổi hành vi**, **không sửa tệp test**, **không sửa lỗi khác**.

| Route | Cách gọi helper | Body rỗng (`""` / khoảng trắng) | JSON lỗi (`"{bad"`) | Body `"null"` |
|---|---|---|---|---|
| `POST /api/bookings` | `readJsonBody(request)` (`allowEmpty: false`) | `400 {"error":"Dữ liệu không hợp lệ"}` | `400 {"error":"Dữ liệu không hợp lệ"}` | `400 {"error":"Thông tin chưa hợp lệ"}` |
| `PATCH/POST /api/bookings/:id/cancel` | `readJsonBody(request, {allowEmpty: true})` | Coi như `{}` → `scope = 'single'` (`200`) | `400 {"error":"Dữ liệu không hợp lệ"}` | Coi như `{}` → `scope = 'single'` (`200`) |
| `PATCH /api/bookings/:id/reschedule` | `readJsonBody(request, {allowEmpty: true})` | Coi như `{}` → `400 {"error":"Giờ kết thúc phải sau giờ bắt đầu"}` | `400 {"error":"Dữ liệu không hợp lệ"}` | Coi như `{}` → `400 {"error":"Giờ kết thúc phải sau giờ bắt đầu"}` |

## 2. Kết quả kiểm chứng trước / sau

| Kiểm tra | Kết quả | Bằng chứng |
|---|---|---|
| Test trước refactor | 27/27 pass | [evidence/test-before.txt](evidence/test-before.txt) |
| Capture API trước refactor | 15/15 response | [before.txt](before.txt) / [evidence/before.txt](evidence/before.txt) |
| Test sau refactor | 27/27 pass | [evidence/test-after.txt](evidence/test-after.txt) |
| Capture API sau refactor | 15/15 response | [after.txt](after.txt) / [evidence/after.txt](evidence/after.txt) |
| `git diff --no-index before.txt after.txt` | **0 dòng khác biệt** (`DIFF_EXIT=0`) | [evidence/diff-before-after.txt](evidence/diff-before-after.txt) |
| Commit refactor riêng | `c649075 refactor: extract shared readJsonBody helper` (`server/index.js`, +21/-23) | `git show c649075` |
| Kiểm không sửa tệp test | `git diff 94c2c0c -- tests/` rỗng | — |
