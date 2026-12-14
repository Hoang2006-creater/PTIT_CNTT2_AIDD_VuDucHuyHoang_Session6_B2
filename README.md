# AIDD · Session 06 · Bài 2

**Vũ Đức Huy Hoàng · CNTT2**

[Xem bài làm](./starter/) · [Đọc bản phản biện](./starter/review.md) · [Xem quy ước của nhóm](./starter/device-api/AGENTS.md)

**Quyết định trả lại bản agent.** Cả 11 test đều qua, nhưng bước kiểm tên phát hiện 4 lỗi. Hai hàm mới còn lặp lại logic xử lý mã thiết bị. Ví dụ, `cleanCode` xóa cả khoảng trắng giữa mã nên API gộp `l t-2` và `lt-2` thành một thiết bị.

## Kiểm tra bài

Chạy `npm test` trong `starter/device-api` để kiểm tra chức năng.

Bản trên GitHub không chứa thư mục Git riêng của `device-api`. Để kiểm tra cả lịch sử hai commit của Nam, hãy dùng một bản mới của thư mục `in-class` trong gói đề gốc.

1. Trong `in-class/starter`, chạy `node setup-repo.js`.
2. Chép [review.md](./starter/review.md) vào `in-class/starter/` và [AGENTS.md](./starter/device-api/AGENTS.md) vào `in-class/starter/device-api/`.
3. Trong `in-class`, chạy `python check.py`.

Bài có sử dụng AI để phân tích mã, chạy kiểm tra và soạn hai tệp Markdown. Đề bài quy định mức AI-0.
