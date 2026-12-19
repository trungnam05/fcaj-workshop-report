---
title: "Worklog Tuần 2"
date: 2026-10-05
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2

- Phân biệt các thành phần của AWS Identity and Access Management (IAM).
- Xác định thông tin cần chuẩn bị khi khởi tạo EC2 và cấp quyền cho ứng dụng trên máy.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Tìm hiểu cách tổ chức IAM User theo IAM Group. | 05/10/2026 | 05/10/2026 | [AWS IAM](https://000002.awsfcaj.com/vi/) |
| 3 | Phân tích quyền truy cập tài nguyên trong một IAM policy mẫu. | 06/10/2026 | 06/10/2026 | [AWS IAM](https://000002.awsfcaj.com/vi/) |
| 4 | Tìm hiểu AMI, loại máy, key pair và Security Group. | 07/10/2026 | 07/10/2026 | [Amazon EC2](https://000004.awsfcaj.com/vi/) |
| 5 | Tìm hiểu cách ứng dụng trên EC2 truy cập dịch vụ AWS thông qua IAM Role. | 08/10/2026 | 08/10/2026 | [IAM Role for EC2](https://000048.awsfcaj.com/vi/) |
| 6 | So sánh cách lưu trữ website tĩnh trên S3 với cách chạy ứng dụng trên EC2. | 09/10/2026 | 09/10/2026 | [Amazon S3](https://000057.awsfcaj.com/vi/) |

*Ngày học trong bảng là ước lượng theo tiến độ của tuần.*

### Kết quả đạt được tuần 2

- Phân biệt được các thành phần trong **AWS IAM** qua ví dụ phân quyền theo nhóm.
  - **User** đại diện cho một danh tính trong tài khoản AWS.
  - **Group** tập hợp những người dùng có cùng nhu cầu truy cập.
  - **Policy** quy định thao tác được phép hoặc bị từ chối trên từng tài nguyên.
  - **Role** cho phép ứng dụng nhận thông tin xác thực tạm thời để gọi dịch vụ AWS.
- Xác định được các lựa chọn khi khởi tạo **Amazon EC2**.
  - AMI cung cấp hệ điều hành và phần mềm ban đầu. Loại máy quyết định cấu hình CPU và bộ nhớ.
  - Key pair dùng để xác thực khi đăng nhập SSH. Security Group kiểm soát kết nối đến và đi từ máy.
- Giải thích được cách ứng dụng trên EC2 đọc tệp từ **Amazon S3** bằng quyền của role gắn với máy.
