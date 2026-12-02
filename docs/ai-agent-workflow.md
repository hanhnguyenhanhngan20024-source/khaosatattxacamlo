# Quy trình dùng AI agent với repo này

## Cách giao việc

1. Tạo issue bằng mẫu **Việc cho AI agent**.
2. Ghi rõ kết quả cần đạt, phạm vi được sửa và tiêu chí hoàn thành.
3. Agent tạo nhánh riêng, sửa file và mở pull request.
4. Người duyệt kiểm tra pull request, yêu cầu sửa thêm nếu cần, rồi mới merge.

## Ví dụ issue tốt

**Kết quả cần đạt:** Thêm nút xuất Excel cho dữ liệu đã nhập trong phiếu khảo sát.

**Phạm vi được sửa:** Chỉ sửa `khaosat-attt.html`; không đổi nội dung câu hỏi, không gửi dữ liệu ra máy chủ ngoài.

**Tiêu chí hoàn thành:** Mở trang, nhập dữ liệu mẫu, bấm xuất Excel, file tải xuống mở được và có các cột tương ứng với dữ liệu đã nhập.

## Việc không giao tự động

- Merge pull request khi chưa duyệt.
- Thay đổi nội dung pháp lý/kỹ thuật của phiếu khảo sát khi chưa có căn cứ.
- Thêm API gửi dữ liệu ra ngoài, thêm khóa truy cập hoặc dữ liệu cá nhân vào repo.
