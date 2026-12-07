# Báo cáo bài N2 — "Không có test nào lỗi"

## 1. Kết quả `npm test` trước và sau mỗi lần sửa

| Giai đoạn | Thay đổi | Kết quả `npm test` |
|---|---|---|
| Trước khi sửa | Chưa sửa gì (`scripts.test` là `node --test test/*.spec.js`) | `# tests 0`, `# pass 0`, `# fail 0` (mã thoát `0`) |
| Sau lần sửa 1 | Sửa `package.json`: đổi `scripts.test` thành `node --test` để khớp 3 tệp `test/*.test.js` | `# tests 4`, `# pass 3`, `# fail 1` (mã thoát `1`) — lỗi tại `test/render.test.js`: `TypeError: Cannot read properties of undefined (reading 'getFullYear')` do `src/render.js` gọi `overdue(tasks)` thiếu tham số `now` |
| Sau lần sửa 2 | Sửa `src/render.js`: truyền đủ tham số `overdue(tasks, now)` | `# tests 4`, `# pass 4`, `# fail 0` (mã thoát `0`) |

## 2. Vì sao câu "không có test nào lỗi" của agent đúng mà vẫn không đủ để nhận

- Câu nói đó **đúng theo nghĩa đen** vì lần chạy `npm test` ban đầu thực sự báo `# fail 0` và kết thúc với mã thoát `0`.
- Tuy nhiên câu đó **không đủ để nhận** vì lệnh `node --test test/*.spec.js` không khớp với tên ba tệp test thật (`test/*.test.js`), dẫn tới `# tests 0` — tức là **không có bài test nào được chạy cả**. Khi số test chạy bằng 0, `fail 0` chỉ là kết quả rỗng chứ không hề kiểm chứng hành vi của mã (thực tế `renderTitle` đang bị lỗi `TypeError` vì gọi `overdue(tasks)` thiếu `now`). Vì vậy, khi đọc kết quả kiểm tra phải luôn kiểm tra **số test đã chạy (`tests`) trước rồi mới xem số lỗi (`fail`)**.
