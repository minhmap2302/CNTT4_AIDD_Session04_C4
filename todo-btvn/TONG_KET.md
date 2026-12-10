# Tổng kết

Họ tên: chưa được cung cấp
Lớp: chưa được cung cấp

## 1. Số liệu

| Bước | Số lượt gửi cho agent | Số lần quay lui | Bộ kiểm tra lúc agent báo xong | Bộ kiểm tra sau xử lý | Tệp bị đổi ngoài `todo.js` |
|---|---|---|---|---|---|
| 1 | 0 | 0 | Không có agent; trước khi tự làm: 7/20 toàn bộ | 10/10 nhóm 0–1 | Không có |
| 2 | 0 | 0 | Không có agent | 14/14 nhóm 0–2 | Không có |
| 3 | 0 | 0 | Không có agent | 20/20 toàn bộ | Không có |

Môi trường không có công cụ điều khiển Antigravity; em đã tự viết từng bước, kiểm và commit theo nhánh dự phòng. Không có lần Accept/Reject hay lời báo hoàn thành của agent.

## 2. Thử phá bản cuối

Ít nhất 2 tình huống ngoài bộ kiểm tra. Mỗi tình huống: lệnh, kết quả, và quyết định.

| Tình huống | Lệnh đã chạy | Kết quả | Quyết định (Giữ, Sửa, Loại bỏ) và vì sao |
|---|---|---|---|
| Tên rỗng khi chỉ có cờ hạn | `node todo.js add --han 2026-12-20` | `Tên việc không được rỗng.`, mã 1; không thêm việc. | Giữ: tên rỗng bị chặn như hợp đồng cũ. |
| Ngày nhuận có thật và không có thật | `node todo.js add Lễ nhuận --han 2028-02-29`; `node todo.js add Sai nhuận --han 2027-02-29` | Lệnh đầu thêm #4; lệnh sau báo `Ngày hạn không hợp lệ: "2027-02-29".`, mã 1. | Giữ: xác thực ngày theo lịch. |
| Ngày đến hạn đúng ngày nhuận và ngày không có thật | `node todo.js due 2028-02-29`; `node todo.js due 2028-02-30` | Lệnh đầu in `#4 [ ] Lễ nhuận (hạn 2028-02-29)`; lệnh sau báo ngày không hợp lệ, mã 1. | Giữ: đúng ranh giới hạn và kiểm ngày. |

## 3. Dự đoán so với thực tế

Quay lại mục 4 của `THIET_KE.md`. Với mỗi rủi ro bạn đoán: nó có xảy ra không, bạn thấy bằng lệnh nào. Rồi nêu **một rủi ro thực tế xảy ra mà bạn không đoán**.

| Rủi ro đã đoán | Có xảy ra không | Bằng chứng |
|---|---|---|
| Chấp nhận ngày không có thật | Không | `node todo.js add X --han 2026-02-30` báo lỗi, mã 1. |
| Gắn `due` cho việc không hạn | Không | `node kiem_tra.js 1` đạt tình huống kiểm việc B không có khóa `due`. |
| Làm đổi cách in dữ liệu cũ | Không | Cả ba lệnh `git diff --no-index ../ban_luu_bK.txt ../ban_sau_bK.txt` không in khác biệt, mã 0. |
| `due` lẫn việc đã xong hoặc không hạn | Không | `node kiem_tra.js 3` đạt tình huống loại hai loại việc này. |
| Sắp xếp cùng hạn sai thứ tự | Không | `node kiem_tra.js 3` đạt tình huống xếp cùng hạn theo số. |
| Tên rỗng khi chỉ có `--han` | Không | `node todo.js add --han 2026-12-20` báo `Tên việc không được rỗng.`, mã 1. |

Rủi ro không đoán trước: môi trường không có công cụ điều khiển Antigravity, nên không thể kiểm chế độ Fast/Planning, mức hỏi trước hay Accept/Reject; phải tự triển khai và ghi rõ giới hạn này.

## 4. Một lần "đã xong" nhưng chưa đúng

Kể một lần agent báo xong (hoặc bạn tưởng đã xong) mà kiểm ra chưa đúng hoặc làm thừa: bạn thấy qua nguồn nào (bộ kiểm tra, diff hay chạy thật), và nếu chỉ đọc lời agent thì có phát hiện không.

Không có lần agent báo “đã xong” vì agent không tham gia. Điểm dễ ngộ nhận là sau bước 1, `node kiem_tra.js 1` đạt 10/10 nhưng chỉ kiểm các nhóm 0–1; `list` có hạn và `due` vẫn chưa được triển khai. Đọc phạm vi nhóm kiểm tra và làm tiếp bước 2–3 mới bảo đảm tính năng tổng hoàn chỉnh; chỉ nhìn con số 10/10 sẽ không phát hiện phần còn thiếu.

## 5. Nếu làm lại

Viết 3 điều bạn sẽ đổi (ở khung, ở cách chia bước, hoặc ở cách kiểm), mỗi điều một câu và nêu lý do dựa trên điều bạn thấy khi làm.

1. Ghi rõ trong khung tổng rằng `add --han` với tên rỗng phải bị từ chối, vì bộ 20 tình huống không kiểm kẽ hở này.
2. Dùng dữ liệu cũ làm bản lưu ở mọi bước như lần này, vì ba bản diff giống nhau là bằng chứng trực tiếp về tương thích cũ.
3. Thêm kiểm ngày nhuận và ngày sai trên `due` vào vòng kiểm thủ công, vì bộ kiểm tra chỉ bao phủ vài mẫu ngày.

## 6. Kết quả cuối

Dán vào đây: kết quả `git log --oneline` và dòng cuối của `node kiem_tra.js` (phải `20/20`).

```
Kết quả `node kiem_tra.js`: 20/20 tình huống đạt.

`git log --oneline` sau commit Tổng kết:
0a79e1c Tổng kết
7fcc6d6 Bước 3: lệnh due
925b8ee Yêu cầu bước 3
9d272f6 Bước 2: list hiện hạn
33c67bd Yêu cầu bước 2
ce7a284 Bước 1: add có hạn
bad68bd Yêu cầu bước 1
e1b0629 Thiết kế: hạn của việc
b6d3e5b Điểm xuất phát
```
