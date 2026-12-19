---
title: "Worklog Tuần 10"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10

- Thử kết nối đến Amazon EC2 từ PowerShell và xác định nguyên nhân khi SSH từ chối khóa.
- Tìm hiểu cách nhân viên tiếp nhận và xử lý hội thoại trên OmniInbox.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 6 | Sắp xếp lại ghi chú về AWS Budgets, AWS Support và IAM để tra cứu trong lúc làm lab. | 04/12/2026 | 04/12/2026 | [Cloud Journey](https://cloudjourney.awsfcaj.com/1-explore/) |
| 6 | Thử SSH từ PowerShell và kiểm tra quyền đọc tệp `.pem` sau khi OpenSSH từ chối sử dụng khóa. | 04/12/2026 | 04/12/2026 | [EC2](https://000004.awsfcaj.com/) |
| 7 | Tìm hiểu tình huống hai nhân viên cùng mở một hội thoại và cần biết ai đang phụ trách trả lời. | ~05/12/2026 | ~05/12/2026 | OmniInbox |

### Kết quả đạt được tuần 10

- Tổng hợp ghi chú về **AWS Budgets, AWS Support và IAM** để tra cứu trong quá trình thực hành.
- Xác định được nguyên nhân OpenSSH bỏ qua tệp khóa `.pem` trên Windows.
  - PowerShell trả về `Permission denied (publickey)`. Cảnh báo phía trên cho biết một nhóm người dùng khác vẫn có quyền đọc khóa riêng.
  - Sau lần chỉnh quyền đầu tiên, OpenSSH vẫn từ chối khóa. Phiên SSH thành công được ghi lại ở [tuần 11](../1.11-week11/).
- Bắt đầu tìm hiểu **OmniInbox** vào khoảng ngày 05/12. Xác định hai tình huống cần kiểm tra trên giao diện nhân viên.
  - Hai nhân viên cùng mở một hội thoại cần biết ai đang phụ trách trả lời.
  - Khi khách gửi tin mới, cần kiểm tra cả thời điểm tin xuất hiện trên giao diện và nội dung lưu trong lịch sử.
