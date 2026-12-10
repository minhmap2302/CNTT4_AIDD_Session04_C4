# Lời giao cho từng bước

Họ tên: chưa được cung cấp
Lớp: chưa được cung cấp

Mỗi bước một khung bốn phần, nhỏ hơn khung tổng ở `THIET_KE.md`. Khung bước sau phải nói rõ bước trước đã xong những gì (đó là phần Bối cảnh của nó). Tiêu chí mỗi bước 3 đến 6 gạch. Commit khung của bước **trước khi giao** (`Yêu cầu bước K`); đã commit thì không sửa khối `text` đó nữa, câu sửa gửi thêm cho agent thì ghi vào nhật ký.

## Bước 1

```text
Mục tiêu: Cho `add <tên việc> --han <YYYY-MM-DD>` lưu hạn hợp lệ cùng việc.
Bối cảnh: `todo.js` hiện có `add`, `list`, `done`, lưu `todos.json` cạnh mã. Bước này chỉ thêm dữ liệu `due`; bước sau mới đổi cách `list` in hạn.
Ràng buộc: Chỉ sửa `todo.js`, không cài gói; không đổi lệnh cũ, cấu trúc việc cũ hay dữ liệu cũ. `--han` nằm cuối; tên rỗng và ngày sai phải báo một dòng, mã 1, không ghi dữ liệu.
Tiêu chí hoàn thành:
- `node todo.js add Gửi lịch demo --han 2026-12-20` in `Đã thêm #1: Gửi lịch demo (hạn 2026-12-20)` và lưu `due` là chuỗi ngày.
- `node todo.js add B` in `Đã thêm #2: B` và việc #2 không có trường `due`.
- `node todo.js add A --han 20-12-2026` báo sai định dạng, mã 1, giữ nguyên dữ liệu.
- `node todo.js add A --han 2026-02-30` báo ngày không có thật, mã 1, giữ nguyên dữ liệu.
- `node todo.js add A --han` báo thiếu ngày, mã 1, giữ nguyên dữ liệu.
- `node todo.js add --han 2026-12-20` báo tên rỗng, mã 1, giữ nguyên dữ liệu.
```

## Bước 2

```text
Mục tiêu: Cho `list` hiển thị hạn của việc có trường `due`.
Bối cảnh: Bước 1 đã cho `add ... --han` xác thực ngày, lưu `due` là chuỗi và in hạn khi thêm; `todo.js` vẫn có `list`, `done`, dữ liệu cũ không có `due`.
Ràng buộc: Chỉ sửa `todo.js`, không cài gói hay đổi dữ liệu cũ; giữ nguyên lệnh cũ và cách in việc không hạn. Không xóa trường `due` khi `done`.
Tiêu chí hoàn thành:
- Sau `node todo.js add A --han 2026-12-20`, `node todo.js list` in `#1 [ ] A (hạn 2026-12-20)`.
- Sau `node todo.js done 1`, `node todo.js list` in `#1 [x] A (hạn 2026-12-20)`.
- Sau `node todo.js add B`, `node todo.js list` in việc B như cũ: `#2 [ ] B`.
- Trên `mau_du_lieu/todos_cu.json`, `node todo.js list` in các việc không hạn y như bản lưu trước bước.
```

## Bước 3

```text
Mục tiêu: Thêm lệnh `due [<ngày>]` để xem việc chưa xong có hạn đến hoặc quá ngày chỉ định.
Bối cảnh: Bước 1 đã lưu `due` hợp lệ khi `add --han`; bước 2 đã cho `list` hiện hạn, còn dữ liệu cũ không có `due` vẫn in như trước. `todo.js` có `add`, `list`, `done`.
Ràng buộc: Chỉ sửa `todo.js`, giữ nguyên ba lệnh cũ và dữ liệu cũ; không cài gói. `due` chỉ đọc, mặc định ngày hiện tại, ngày sai báo một dòng và mã 1.
Tiêu chí hoàn thành:
- Với A hạn 2026-12-18 và B hạn 2026-12-20 chưa xong, `node todo.js due 2026-12-20` in A với `(hạn 2026-12-18, quá hạn)` trước B với `(hạn 2026-12-20)`.
- Với hai việc cùng hạn 2026-12-18, `node todo.js due 2026-12-20` in số nhỏ trước; bỏ việc đã xong và việc không hạn.
- `node todo.js due 2000-01-01` in `Không có việc đến hạn.` và thoát mã 0 khi không có việc phù hợp.
- `node todo.js due abc` in một dòng báo ngày sai, thoát mã 1, không đổi `todos.json`.
- Với việc hạn đúng ngày máy, `node todo.js due` in việc đó không có chữ `quá hạn` và không đổi `todos.json`.
```
