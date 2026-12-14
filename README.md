# AIDD · Session 06 · Bài 2

**Vũ Đức Huy Hoàng · CNTT2**

[Tải bài đầy đủ (ZIP)](./CNTT2_AIDD_Session06_InClass.zip) · [Đọc bản phản biện](./starter/review.md) · [Xem quy ước của nhóm](./starter/device-api/AGENTS.md)

**Quyết định trả lại bản agent.** Cả 11 test đều qua, nhưng bước kiểm tên phát hiện 4 lỗi. Hai hàm mới còn lặp lại logic xử lý mã thiết bị. Ví dụ, `cleanCode` xóa cả khoảng trắng giữa mã nên API gộp `l t-2` và `lt-2` thành một thiết bị.

## Kiểm tra bài

Bạn có thể xem trực tiếp [toàn bộ mã nguồn, dữ liệu và bài làm](./starter/) trên GitHub. Để chạy `check.py`, hãy dùng [bản ZIP](./CNTT2_AIDD_Session06_InClass.zip) vì tệp này giữ cả thư mục `device-api/.git` với hai commit của Nam và các thay đổi chưa commit.

Giải nén ZIP vào thư mục riêng. Từ thư mục `in-class` của gói đề gốc, chạy lệnh sau với đường dẫn đến thư mục vừa giải nén.

```sh
python check.py "duong/dan/den/starter"
```

Bản giải nén đạt **22/22 mục tự kiểm** với Node.js 22.24.0 và Python 3.12. Kết quả này chỉ áp dụng cho bộ kiểm tra công khai.

Bài có sử dụng AI để phân tích mã, chạy kiểm tra và soạn hai tệp Markdown. Đề bài quy định mức AI-0.
