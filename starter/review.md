# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Chạy trong `device-api` với Node.js 22.24.0. Theo `git show 671b810` và `package.json`, nhóm đã bỏ `npm run all`. Lệnh kiểm đầy đủ chạy test rồi mới chạy `scripts/check_names.js`.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `# tests 11`, `# pass 11`, `# fail 0` (11/11 qua, mã thoát 0). |
| `npm run check` | `# tests 11`, `# pass 11`, `# fail 0`. Bước tiếp theo báo `Kiểm tên: 4 chỗ sai.` (mã thoát 1). |

## Chỗ sai quy ước

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| `src/routes/checkList.js` có chữ L viết hoa. Tên theo quy ước là `check_list.js`. | 6 | `git status --short` liệt kê tệp mới. `npm run check` báo `Sai tên tệp: src/routes/checkList.js`. |
| `test/checkList.test.js` cũng phải dùng gạch dưới, viết thành `test/check_list.test.js`. | 6 | `npm run check` báo `Sai tên tệp: test/checkList.test.js`. |
| `GET /devices/checkList` dùng chữ hoa giữa từ. Đường dẫn đúng là `/devices/check-list`. | 7 | `git diff` cho thấy đường dẫn mới ở dòng 9 của `src/server.js`. Hai test ở dòng 10 và 16 của `test/checkList.test.js` đều gọi cùng đường dẫn này nên vẫn qua. |
| Hàm xử lý `getCheckList` thiếu tiền tố `on`. Có thể đặt là `onCheckList`. | 8 | `npm run check` báo `Sai tên hàm xử lý: getCheckList cho GET /devices/checkList (bắt đầu bằng on)`. |
| Agent đặt hàm xử lý ở `src/routes/checkList.js` thay vì viết cùng các hàm khác trong `src/routes/devices.js`. | 8 | Dòng 4 và 9 của `src/server.js` nhập tệp riêng và đăng ký `checkList.getCheckList` trong bảng `routes`. |
| `cleanCode` viết lại việc chuẩn hóa mã của `normalizeCode`, nhưng xóa cả khoảng trắng ở giữa mã. | 4, 10 | So sánh dòng 5–7 và 20 của `src/routes/checkList.js` với dòng 4–6 của `src/lib/text.js`. Hàm chung dùng `trim()` để bỏ khoảng trắng ở hai đầu trước khi viết hoa. |
| `codeOrder` viết lại việc xếp mã của `compareCode`. Cả hai so phần chữ rồi so phần số để `LT-2` đứng trước `LT-10`. | 4, 10 | Dòng 10–15 và 21 của `src/routes/checkList.js` dùng `localeCompare` và `parseInt`. Dòng 9–14 của `src/lib/text.js` đã có hàm so mã mà `src/routes/devices.js` gọi ở dòng 10. |

**Ví dụ kiểm tra khoảng trắng.** Khi gọi `GET /devices/checkList?codes=lt-2,l%20t-2`, API chỉ trả về một thiết bị `LT-2`. Cả hai đầu vào qua `cleanCode` đều thành `LT-2` nên `Set` gộp chúng lại. Với cùng đầu vào, `normalizeCode` trả về hai mã khác nhau là `LT-2` và `L T-2`.

## Quyết định

Quyết định: Trả lại

Lý do: Cả 11 test đều qua nhưng bước kiểm tên phát hiện 4 lỗi. Cần sửa tên, chuyển hàm xử lý về `src/routes/devices.js` và dùng lại `normalizeCode`, `compareCode` để các route xử lý mã nhất quán.
