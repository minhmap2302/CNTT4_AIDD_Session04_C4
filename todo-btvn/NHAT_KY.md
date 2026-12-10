# Nhật ký Bài tổng hợp: hạn của việc

- Họ tên: chưa được cung cấp
- Lớp: chưa được cung cấp
- Ngày làm: 10/12/2026

Môi trường này không có công cụ điều khiển Antigravity, nên chưa thể giao việc, chọn chế độ hay duyệt thay đổi. Cả ba bước được tự triển khai theo nhánh dự phòng của phiếu; các lượt gửi agent và quay lui đều bằng 0.

Mỗi bước điền một khối. Cột "Quyết định" chỉ ghi Giữ, Sửa hoặc Loại bỏ. Nếu không thấy chỗ hỏng, ghi một dòng "Không thấy chỗ hỏng" kèm bằng chứng.

## Bước 1: add có hạn

- Chế độ và mức hỏi trước đã dùng: chưa dùng được; thiết kế chọn Fast, hỏi trước từng lệnh và thay đổi.

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 1` | 10/10 đạt, không hỏng. |
| Diff | `git status --short`, `git diff --stat` | Trước khi ghi nhật ký chỉ `todo.js` đổi: 16 dòng thêm, 1 dòng sửa; không có agent tham gia. |
| Chạy thật | `node todo.js add Gửi lịch demo --han 2026-12-20`; `node todo.js add X --han 2026-02-30`; `node todo.js add --han 2026-12-20` | Trên dữ liệu mẫu in `Đã thêm #4: Gửi lịch demo (hạn 2026-12-20)`; hai lệnh sau báo lỗi một dòng, mã 1. |
| Bản lưu | `git diff --no-index ../ban_luu_b1.txt ../ban_sau_b1.txt` | Không có khác biệt, mã 0. |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Lưu `due` chỉ khi có `--han` và xác thực ngày | Giữ | 10/10, ngày 2026-02-30 bị từ chối. |
| Không thấy chỗ hỏng trong bước 1 | Giữ | Diff chỉ có mã phục vụ `add`; bản lưu dữ liệu cũ giống nhau. |

Số lượt gửi cho agent: 0 | Số lần quay lui: 0 | Bộ kiểm tra ngay khi agent báo xong: không có | Sau khi tự xử lý: 10/10

## Bước 2: list hiện hạn

- Chế độ và mức hỏi trước đã dùng: chưa dùng được; thiết kế chọn Fast, hỏi trước từng lệnh và thay đổi.

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 2` | 14/14 đạt. |
| Diff | `git status --short`, `git diff --stat` | Trước khi ghi nhật ký chỉ `todo.js` đổi: 1 dòng thêm, 1 dòng sửa. |
| Chạy thật | `node todo.js add A --han 2026-12-20`; `node todo.js list`; `node todo.js done 4`; `node todo.js list` | Trên dữ liệu cũ, #4 hiện `#4 [ ] A (hạn 2026-12-20)`, sau `done` là `#4 [x] A (hạn 2026-12-20)`; #1–#3 in như trước. |
| Bản lưu | `git diff --no-index ../ban_luu_b2.txt ../ban_sau_b2.txt` | Không có khác biệt, mã 0. |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Chỉ thêm hậu tố hạn khi `due` tồn tại | Giữ | 14/14 và bản lưu dữ liệu cũ giống nhau. |
| Không thấy chỗ hỏng trong bước 2 | Giữ | Diff chỉ có dòng in `list`, không thêm tệp. |

Số lượt gửi cho agent: 0 | Số lần quay lui: 0 | Bộ kiểm tra ngay khi agent báo xong: không có | Sau khi tự xử lý: 14/14

## Bước 3: lệnh due

- Chế độ và mức hỏi trước đã dùng: chưa dùng được; thiết kế chọn Planning, hỏi trước từng lệnh và thay đổi.

| Nguồn bằng chứng | Lệnh đã chạy | Kết quả đọc được |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 3` | 20/20 đạt. |
| Diff | `git status --short`, `git diff --stat` | Trước khi ghi nhật ký chỉ `todo.js` đổi: 21 dòng thêm, 2 dòng sửa. |
| Chạy thật | `node todo.js add Nộp báo cáo --han 2026-12-18`; `node todo.js add Họp nhóm --han 2026-12-20`; `node todo.js due 2026-12-20`; `node todo.js due abc` | Trên dữ liệu cũ, #4 in `(hạn 2026-12-18, quá hạn)` trước #5 `(hạn 2026-12-20)`; `abc` báo một dòng và mã 1. |
| Bản lưu | `git diff --no-index ../ban_luu_b3.txt ../ban_sau_b3.txt` | Không có khác biệt, mã 0. |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Lọc việc chưa xong có hạn, xếp ngày rồi số, đánh dấu quá hạn | Giữ | 20/20; chạy thật in đúng thứ tự và dấu quá hạn. |
| `due` chỉ đọc và dữ liệu cũ giữ nguyên | Giữ | Bộ kiểm tra xác nhận tệp dữ liệu không đổi; hai bản lưu giống nhau. |
| Không thấy chỗ hỏng trong bước 3 | Giữ | Diff chỉ thêm `due`, đăng ký lệnh và cập nhật hướng dẫn, không thêm tệp. |

Số lượt gửi cho agent: 0 | Số lần quay lui: 0 | Bộ kiểm tra ngay khi agent báo xong: không có | Sau khi tự xử lý: 20/20
