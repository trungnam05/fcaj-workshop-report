---
title: "Worklog Tuần 10"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10

- Tìm hiểu cách kết nối SSH đến Amazon EC2 từ PowerShell và xử lý lỗi khi SSH từ chối khóa.
- Làm quen với quy trình tiếp nhận và xử lý hội thoại trên OmniInbox.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Bắt đầu dự kiến | Hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu AWS Budgets<br> + Ngân sách chi phí theo tháng<br> + Ngưỡng cảnh báo và địa chỉ nhận thông báo | 30/11/2026 | 30/11/2026 | [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) |
| 3 | - Tổng hợp tài liệu hỗ trợ khi làm lab<br> + Hướng dẫn xử lý lỗi của từng dịch vụ<br> + Các kênh liên hệ AWS Support | 01/12/2026 | 01/12/2026 | [AWS Support](https://docs.aws.amazon.com/awssupport/latest/user/getting-started.html) |
| 4 | - Ôn lại cách đọc quyền IAM<br> + Thao tác và tài nguyên trong policy<br>- Tìm nguyên nhân một yêu cầu bị từ chối quyền | 02/12/2026 | 02/12/2026 | [IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/troubleshoot_access-denied.html) |
| 5 | - Chuẩn bị kết nối SSH từ Windows đến EC2<br> + Địa chỉ máy và tên đăng nhập<br> + Tệp khóa riêng .pem<br> + Cổng SSH trong Security Group | 03/12/2026 | 03/12/2026 | [Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-linux-inst-ssh.html) |
| 6 | - Thử đăng nhập EC2 bằng PowerShell<br> + Lỗi Permission denied (publickey)<br> + Cảnh báo quyền đọc tệp khóa của người dùng khác<br>- Kiểm tra quyền trên tệp .pem | 04/12/2026 | 04/12/2026 | [EC2](https://000004.awsfcaj.com/) |

### Kết quả đạt được tuần 10

- Tổng hợp ghi chú về **AWS Budgets, AWS Support và IAM** để tra cứu trong quá trình thực hành.
- Xác định được nguyên nhân OpenSSH bỏ qua tệp khóa `.pem` trên Windows.
  - PowerShell trả về `Permission denied (publickey)`. Cảnh báo phía trên cho biết một nhóm người dùng khác vẫn có quyền đọc khóa riêng.
  - Sau lần chỉnh quyền đầu tiên, OpenSSH vẫn từ chối khóa. Phiên SSH thành công được ghi lại ở [tuần 11](../1.11-week11/).
- Bắt đầu tìm hiểu **OmniInbox** vào khoảng ngày 05/12. Xác định hai tình huống cần kiểm tra trên giao diện nhân viên.
  - Hai nhân viên cùng mở một hội thoại cần biết ai đang phụ trách trả lời.
  - Khi khách gửi tin mới, cần kiểm tra cả thời điểm tin xuất hiện trên giao diện và nội dung lưu trong lịch sử.
