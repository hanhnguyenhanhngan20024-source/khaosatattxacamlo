# Khảo sát ATTT Cam Lộ

Repo chứa phiếu khảo sát hệ thống thông tin phục vụ hồ sơ đề xuất cấp độ an toàn thông tin cấp độ 2.

## File chính

- `khaosat-attt.html`: phiếu khảo sát chạy trực tiếp trên trình duyệt.

## Làm việc với AI agent

Repo đã có mẫu hướng dẫn để phối hợp với AI agent qua GitHub:

- `AGENTS.md`: quy tắc và quy trình làm việc cho agent.
- `.github/ISSUE_TEMPLATE/ai-agent-task.yml`: mẫu tạo việc cho agent.
- `.github/pull_request_template.md`: mẫu mô tả pull request để kiểm tra trước khi merge.
- `docs/ai-agent-workflow.md`: ví dụ cách giao việc và duyệt kết quả.

Nguyên tắc chính: agent làm việc trên nhánh riêng, tạo pull request, người duyệt kiểm tra rồi mới merge vào `main`.
