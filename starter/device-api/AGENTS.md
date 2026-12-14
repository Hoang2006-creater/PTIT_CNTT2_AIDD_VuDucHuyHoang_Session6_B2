## Lệnh

- `npm start` mở API để xem thiết bị tại http://localhost:3000/devices.
- `npm test` chạy các test trong thư mục test.
- `npm run check` chạy toàn bộ test rồi kiểm tên tệp, đường dẫn và hàm xử lý route trước khi bàn giao.

## Cấu trúc thư mục

- `src/routes/devices.js` chứa các hàm xử lý thiết bị. Bảng `routes` trong `src/server.js` ánh xạ phương thức và đường dẫn đến từng hàm.
- `src/lib/text.js` cung cấp `normalizeCode`, `compareCode` và `sameName`.
- `src/lib/reply.js` cung cấp `reply`, `replyError` và `readBody`.
- `src/store/device_store.js` đọc và ghi dữ liệu qua `readDevices` và `writeDevices`.
- `test/start_server.js` cung cấp `startServer` để chạy test trên bản sao tạm của `data/devices.json`.

## Quy ước code

- Viết tên tệp bằng chữ thường, nối từ bằng dấu gạch dưới như `device_store.js`. Tệp test theo cùng quy tắc và có đuôi `.test.js`, ví dụ `devices.test.js`.
- Viết từng đoạn đường dẫn route bằng chữ thường, nối từ bằng dấu gạch ngang như `/device-groups`. Viết tham số bằng chữ thường như `/devices/:code/borrow`.
- Đặt tên hàm xử lý route bằng `on` + tên việc bắt đầu bằng chữ hoa, ví dụ `onListDevices`.
- Viết hàm trong `src/routes/devices.js`, xuất hàm và đăng ký trong bảng `routes` của `src/server.js`. Đặt đường dẫn cố định trước đường dẫn có `:code`.
- Dùng lại `normalizeCode` để bỏ khoảng trắng hai đầu và viết hoa mã, `compareCode` để xếp theo phần chữ rồi phần số (`LT-2` trước `LT-10`).
- Dùng `sameName` để so tên người mượn, bỏ qua khác biệt hoa thường và khoảng trắng thừa.
- Gọi `reply(res, status, data)` khi thành công để trả `{ "ok": true, "data": ... }`.
- Gọi `replyError(res, status, code, message)` khi có lỗi để trả `{ "ok": false, "code": "...", "message": "..." }`.

## Không được làm

- Không sửa tay hoặc để mã chạy thử ghi vào `data/devices.json` (đây là sổ mượn thật của nhóm).
- Không viết lại các hàm có sẵn trong `src/lib/text.js` (các route cần xử lý mã và tên theo cùng một cách).
- Không sửa `scripts/check_names.js` để vượt qua kiểm tra (đây là quy tắc chung của nhóm, sai tên thì sửa tên).
- Không cài thêm gói npm (API chỉ dùng các mô-đun có sẵn của Node.js).
- Không tự commit thay Nam (Nam cần đọc diff trước khi tự commit).
