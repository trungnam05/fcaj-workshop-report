---
title: "Worklog Tuần 6"
date: 2026-11-02
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6

- Tìm hiểu cách lưu thông tin đăng nhập bằng AWS Secrets Manager và quản lý khóa mã hóa bằng AWS KMS.
- Nắm được cách Amazon Cognito xác thực người dùng ứng dụng web.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Bắt đầu dự kiến | Hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu AWS Secrets Manager<br> + Thông tin đăng nhập cơ sở dữ liệu<br> + Cách ứng dụng lấy thông tin kết nối RDS | 02/11/2026 | 02/11/2026 | [Secrets Manager](https://000096.awsfcaj.com/) |
| 3 | - Tìm hiểu AWS Key Management Service (KMS)<br> + Khóa mã hóa và quyền sử dụng khóa<br>- Đọc ví dụ mã hóa đối tượng trên S3 | 03/11/2026 | 03/11/2026 | [AWS KMS](https://000033.awsfcaj.com/vi/) |
| 4 | - Tìm hiểu Amazon Cognito<br> + User Pool<br> + App Client<br> + Thông tin đăng nhập của người dùng | 04/11/2026 | 04/11/2026 | [Amazon Cognito](https://000141.awsfcaj.com/vi/) |
| 5 | - Tìm hiểu luồng đăng nhập của ứng dụng web<br> + Gửi thông tin đăng nhập đến Cognito<br> + Nhận token sau khi xác thực thành công | 05/11/2026 | 05/11/2026 | [Amazon Cognito](https://000141.awsfcaj.com/vi/) |
| 6 | - Phân biệt các loại thông tin xác thực<br> + Token của người dùng sau khi đăng nhập<br> + Thông tin kết nối cơ sở dữ liệu của ứng dụng<br>- Đối chiếu với quyền truy cập AWS qua IAM Role | 06/11/2026 | 06/11/2026 | [Amazon Cognito](https://000141.awsfcaj.com/vi/)<br>[Secrets Manager](https://000096.awsfcaj.com/)<br>[IAM Role for EC2](https://000048.awsfcaj.com/vi/) |

### Kết quả đạt được tuần 6

- Phân biệt được phạm vi sử dụng của ba dịch vụ trong các bài bảo mật.
  - **Secrets Manager** lưu thông tin đăng nhập mà ứng dụng cần để kết nối với RDS.
  - **AWS KMS** quản lý khóa dùng để mã hóa dữ liệu, chẳng hạn tệp lưu trên S3.
  - **Amazon Cognito** xử lý việc đăng ký và đăng nhập của người dùng ứng dụng.
