# Hướng dẫn cho AI agent

Repo này chứa phiếu khảo sát hệ thống thông tin phục vụ hồ sơ đề xuất cấp độ an toàn thông tin cấp độ 2. File chính hiện tại là `khaosat-attt.html`.

## Nguyên tắc làm việc

- Chỉ làm việc trong phạm vi issue hoặc yêu cầu được giao.
- Không tự merge pull request, không tự đóng issue khi chưa được duyệt.
- Không thêm token, mật khẩu, mã OTP, dữ liệu cá nhân hoặc thông tin nhạy cảm vào repo.
- Giữ nội dung tiếng Việt rõ ràng, đúng thuật ngữ hành chính/kỹ thuật đang dùng trong file.
- Ưu tiên sửa nhỏ, dễ kiểm tra; không đổi cấu trúc lớn nếu issue không yêu cầu.
- Dữ liệu khảo sát đang xử lý cục bộ trong trình duyệt; không thêm gửi dữ liệu ra ngoài nếu chưa có yêu cầu rõ ràng và phê duyệt riêng.

## Quy trình đề xuất

1. Đọc issue và xác định kết quả cần đạt, phạm vi file được sửa, tiêu chí hoàn thành.
2. Tạo nhánh riêng cho từng việc, ví dụ `agent/<mô-tả-ngắn>`.
3. Sửa file, tự kiểm tra lại bằng cách mở trang HTML hoặc kiểm tra cú pháp liên quan.
4. Tạo pull request về `main`, ghi rõ đã sửa gì, đã kiểm tra thế nào, còn điểm nào cần người duyệt quyết định.
5. Chờ người duyệt kiểm tra trước khi merge.

## Kiểm tra trước khi tạo pull request

- Trang `khaosat-attt.html` mở được, không lỗi hiển thị rõ ràng.
- Các nút, trường nhập liệu và phần in/xuất dữ liệu liên quan đến thay đổi vẫn hoạt động.
- Không làm mất dữ liệu mẫu hoặc thay đổi ý nghĩa câu hỏi khảo sát nếu issue không yêu cầu.
- Pull request mô tả ngắn gọn thay đổi và cách kiểm tra.
