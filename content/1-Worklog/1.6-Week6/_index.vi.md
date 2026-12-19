---
title: "Worklog Tuần 6"
date: 2026-11-02
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

**02/11 – 06/11 · Bảo mật dữ liệu và triển khai ứng dụng**

### Mục tiêu tuần 6

Tìm hiểu cách giữ thông tin đăng nhập ngoài mã nguồn và xác định bước gặp lỗi khi triển khai một phiên bản mới.

### Công việc trong tuần

*Ngày đọc và ôn tập được ước lượng theo tuần.*

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| T2 | Đọc ví dụ ứng dụng lấy mật khẩu cơ sở dữ liệu khi chạy. So sánh với vai trò của khóa mã hóa trong AWS KMS. | 02/11/2026 | 02/11/2026 | [Secrets Manager](https://000096.awsfcaj.com/) |
| T3 | Xem điều kiện trong policy và giới hạn quyền của một IAM role. | 03/11/2026 | 03/11/2026 | [IAM conditions](https://000044.awsfcaj.com/) |
| T4 | Tìm hiểu bước xác thực người dùng trước khi ứng dụng cho phép truy cập dữ liệu. | 04/11/2026 | 04/11/2026 | [Cognito](https://000141.awsfcaj.com/) |
| T5 | Đọc cách đóng gói ứng dụng bằng Docker và chạy tác vụ từ image trên ECS. | 05/11/2026 | 05/11/2026 | [ECS](https://000016.awsfcaj.com/) |
| T6 | Lần theo một thay đổi từ mã nguồn qua bước build đến lúc triển khai. | 06/11/2026 | 06/11/2026 | [CodePipeline](https://000017.awsfcaj.com/) |

### Kết quả đạt được tuần 6

Mật khẩu mà ứng dụng dùng để kết nối cơ sở dữ liệu và khóa dùng để mã hóa mật khẩu có hai mục đích khác nhau. Khi đọc ví dụ, em chú ý xem ứng dụng được phép đọc những thông tin nào.

Nếu pipeline dừng ở bước đóng gói, em sẽ xem log build trước. Nếu tác vụ ECS đã chạy nhưng ứng dụng chưa kết nối được cơ sở dữ liệu, em sẽ kiểm tra cấu hình lúc chạy và quyền đọc thông tin đăng nhập.

<details>
<summary><strong>Tài liệu Cloud Journey liên quan</strong></summary>

- **Phân quyền** · [IAM Identity Center](https://000012.awsfcaj.com/) · [IAM boundaries](https://000030.awsfcaj.com/) · [IAM conditions](https://000044.awsfcaj.com/) · [Security Hub](https://000018.awsfcaj.com/) · [S3 endpoints](https://000111.awsfcaj.com/) · [Cognito](https://000141.awsfcaj.com/)
- **Bảo vệ dữ liệu và ứng dụng** · [WAF](https://000026.awsfcaj.com/) · [KMS](https://000033.awsfcaj.com/) · [Macie](https://000090.awsfcaj.com/) · [Secrets Manager](https://000096.awsfcaj.com/) · [Firewall Manager](https://000097.awsfcaj.com/) · [GuardDuty](https://000098.awsfcaj.com/) · [EC2 Image Builder](https://000099.awsfcaj.com/) · [S3 security](https://000069.awsfcaj.com/)
- **Đóng gói và triển khai** · [Docker](https://000015.awsfcaj.com/) · [ECS](https://000016.awsfcaj.com/) · [ECS & CDK](https://000118.awsfcaj.com/) · [CodePipeline](https://000017.awsfcaj.com/) · [Continuous deployment](https://000023.awsfcaj.com/) · [DevOps](https://000152.awsfcaj.com/)
- **Lưu trữ và xử lý** · [Storage Gateway](https://000024.awsfcaj.com/) · [FSx](https://000025.awsfcaj.com/) · [DynamoDB](https://000039.awsfcaj.com/) · [Step Functions](https://000047.awsfcaj.com/) · [Storage performance](https://000068.awsfcaj.com/)

</details>
