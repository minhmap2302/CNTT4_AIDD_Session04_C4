# Thiết kế: thêm "hạn của việc" cho app Todo

Họ tên: chưa được cung cấp
Lớp: chưa được cung cấp

Đọc `HOP_DONG_V2.md` trước. Điền cả bốn mục. Mục 1 và 2 viết **trước khi giao bất cứ việc gì** cho agent.

## 1. Khung tổng cho cả tính năng

Khung này nói về tính năng nhìn từ xa (chưa tách bước). Tiêu chí hoàn thành 6 đến 10 gạch, mỗi gạch là một lệnh cộng kết quả mong đợi, phải có cả dữ liệu cũ và các trường hợp lỗi.

```text
Mục tiêu: Thêm hạn cho việc khi `add`, hiển thị hạn ở `list` và truy vấn việc đến hạn bằng `due`.
Bối cảnh: App Node 22 trong `todo.js` có `add`, `list`, `done`; lưu `todos.json` cạnh tệp chạy. Dữ liệu cũ không có trường `due`; hợp đồng cũ vẫn có hiệu lực cùng `HOP_DONG_V2.md`.
Ràng buộc: Chỉ sửa `todo.js`, không cài gói npm hay đổi cấu trúc dữ liệu cũ. Lệnh cũ và việc không hạn giữ cách in cũ; lỗi một dòng, mã 1, không đổi dữ liệu; `due` chỉ đọc.
Tiêu chí hoàn thành:
- `node todo.js add "A" --han 2026-12-20` in `Đã thêm #1: A (hạn 2026-12-20)` và lưu trường `due` bằng chuỗi ngày.
- `node todo.js add B` in `Đã thêm #2: B`, lưu việc #2 không có trường `due`.
- `node todo.js add A --han 2026-02-30` in một dòng báo ngày không có thật, mã 1 và giữ nguyên `todos.json`.
- `node todo.js add A --han` in một dòng báo thiếu ngày, mã 1 và giữ nguyên `todos.json`.
- Với hai việc trên, `node todo.js list` in `#1 [ ] A (hạn 2026-12-20)` rồi `#2 [ ] B`.
- Sau `node todo.js done 1`, `node todo.js list` in `#1 [x] A (hạn 2026-12-20)`.
- Với việc #1 chưa xong hạn 2026-12-20, `node todo.js due 2026-12-21` in `#1 [ ] A (hạn 2026-12-20, quá hạn)`; việc không hạn không xuất hiện.
- `node todo.js due abc` in một dòng báo ngày không hợp lệ, mã 1; `node todo.js due 2000-01-01` in `Không có việc đến hạn.` và mã 0.
```

## 2. Chia thành ba bước

Mỗi bước phải: (a) làm xong thì app **vẫn chạy được** và kiểm được ngay, (b) nhỏ đủ để đọc hết diff trong vài phút, (c) có lệnh kiểm riêng. Bước sau dựa trên bước trước.

| Bước | Việc làm | Lệnh kiểm (nêu kết quả mong đợi) | Vì sao đặt ở thứ tự này |
|---|---|---|---|
| 1 | `add ... --han`: xác thực ngày và lưu `due`; chưa đổi `list`. | `node kiem_tra.js 1` đạt 10/10; `node todo.js add A --han 2026-12-20` in hạn. | Dữ liệu phải được lưu trước khi hiển thị; app vẫn chạy dù `list` chưa hiện hạn. |
| 2 | `list` hiện hạn khi có trường `due`, giữ việc cũ như trước. | `node kiem_tra.js 2` đạt 14/14; `node todo.js list` trên dữ liệu cũ in y như bản lưu. | Dựa trên trường `due` của bước 1; không cần sửa lệnh ghi dữ liệu. |
| 3 | `due [ngày]`: lọc, xếp, đánh dấu quá hạn, chỉ đọc. | `node kiem_tra.js 3` đạt 20/20; `node todo.js due 2026-12-21` in việc đúng hạn. | Dùng dữ liệu và định dạng đã ổn ở hai bước trước. |

## 3. Cách giao cho Antigravity cho từng bước

Với mỗi bước chọn **chế độ** (Fast hay Planning) và **mức hỏi trước** (xin duyệt từng lệnh, duyệt từng thay đổi tệp), kèm lý do ngắn. Bước nào dễ lệch hơn thì cần duyệt kỹ hơn.

| Bước | Chế độ | Mức hỏi trước | Lý do |
|---|---|---|---|
| 1 | Fast | Hỏi trước từng lệnh terminal và từng thay đổi tệp | Phạm vi là một nhánh của `add`, đọc diff nhanh. |
| 2 | Fast | Hỏi trước từng lệnh terminal và từng thay đổi tệp | Chỉ đổi cách `list` in việc có hạn. |
| 3 | Planning | Hỏi trước từng lệnh terminal và từng thay đổi tệp | Lọc, xếp và so ngày có nhiều nhánh; cần đọc kỹ diff. |

## 4. Rủi ro đoán trước

Ghi **ít nhất 4 chỗ** bạn đoán agent dễ làm sai hoặc làm thừa trong tính năng này, và cách bạn sẽ phát hiện từng chỗ (lệnh nào, thấy gì). Cuối bài, bạn so với thực tế ở `TONG_KET.md`.

| Chỗ dễ sai | Vì sao tôi đoán vậy | Cách phát hiện (lệnh và kết quả) |
|---|---|---|
| Chấp nhận ngày không có thật | JavaScript tự chuẩn hóa ngày như 2026-02-30 | `node todo.js add A --han 2026-02-30` phải báo lỗi, mã 1. |
| Gắn `due` cho việc không hạn | Dễ thêm trường `due: null` cho mọi việc | `node todo.js add B` rồi đọc `todos.json`: việc B không có khóa `due`. |
| Làm đổi cách in dữ liệu cũ | `list` có thêm nhánh định dạng | `git diff --no-index ../ban_luu_b2.txt ../ban_sau_b2.txt` phải không in gì. |
| `due` lẫn việc đã xong hoặc không hạn | Lọc thiếu điều kiện | `node todo.js due 2026-12-31` chỉ in việc chưa xong có hạn. |
| Sắp xếp cùng hạn sai thứ tự | Chỉ sắp theo ngày | `node kiem_tra.js 3` phải đạt nhóm xếp cùng hạn theo số. |
| Tên rỗng khi chỉ có `--han` | Tách cờ khỏi tên dễ bỏ qua kiểm tra tên | `node todo.js add --han 2026-12-20` phải báo lỗi, không ghi dữ liệu. |
