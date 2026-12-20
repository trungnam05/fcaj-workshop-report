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
| 2 | Tổng hợp cách theo dõi mức chi tiêu của tài khoản trong thời gian làm lab. | 30/11/2026 | 30/11/2026 | [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) |
| 3 | Hệ thống lại các kênh hỗ trợ của AWS để tra cứu khi gặp vấn đề trong bài thực hành. | 01/12/2026 | 01/12/2026 | [AWS Support](https://docs.aws.amazon.com/awssupport/latest/user/getting-started.html) |
| 4 | Rà lại cách đọc quyền IAM khi một thao tác trên tài nguyên bị từ chối. | 02/12/2026 | 02/12/2026 | [IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/troubleshoot_access-denied.html) |
| 5 | Đối chiếu các điều kiện đăng nhập EC2 từ Windows, gồm tên người dùng, địa chỉ máy và tệp khóa riêng. | 03/12/2026 | 03/12/2026 | [Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-linux-inst-ssh.html) |
| 6 | Thử kết nối SSH đến EC2 từ PowerShell và xác định lỗi quyền đọc khóa riêng. | 04/12/2026 | 04/12/2026 | [EC2](https://000004.awsfcaj.com/) |

*Ngày bổ sung được ước lượng theo ghi chú trong tuần (thứ 2, thứ 3, thứ 4, thứ 5).*

*Ngày bắt đầu tìm hiểu OmniInbox là khoảng 05/12.*

### Kết quả đạt được tuần 10

- Tổng hợp ghi chú về **AWS Budgets, AWS Support và IAM** để tra cứu trong quá trình thực hành.
- Xác định được nguyên nhân OpenSSH bỏ qua tệp khóa `.pem` trên Windows.
  - PowerShell trả về `Permission denied (publickey)`. Cảnh báo phía trên cho biết một nhóm người dùng khác vẫn có quyền đọc khóa riêng.
  - Sau lần chỉnh quyền đầu tiên, OpenSSH vẫn từ chối khóa. Phiên SSH thành công được ghi lại ở [tuần 11](../1.11-week11/).
- Bắt đầu tìm hiểu **OmniInbox** vào khoảng ngày 05/12. Xác định hai tình huống cần kiểm tra trên giao diện nhân viên.
  - Hai nhân viên cùng mở một hội thoại cần biết ai đang phụ trách trả lời.
  - Khi khách gửi tin mới, cần kiểm tra cả thời điểm tin xuất hiện trên giao diện và nội dung lưu trong lịch sử.
