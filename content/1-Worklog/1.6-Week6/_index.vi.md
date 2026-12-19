---
title: "Worklog Tuần 6"
date: 2026-11-02
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6

- Phân biệt cách bảo vệ thông tin đăng nhập, quản lý khóa mã hóa và xác thực người dùng.
- Tìm hiểu quy trình đóng gói và triển khai ứng dụng trên Amazon ECS.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Đọc ví dụ quản lý thông tin đăng nhập RDS cho ứng dụng chạy trên Fargate. | 02/11/2026 | 02/11/2026 | [Secrets Manager](https://000096.awsfcaj.com/) |
| 3 | Tìm hiểu cách sử dụng khóa KMS để mã hóa đối tượng S3. | 03/11/2026 | 03/11/2026 | [AWS KMS](https://000033.awsfcaj.com/vi/) |
| 4 | Tìm hiểu cách ứng dụng xác thực người dùng với Cognito. | 04/11/2026 | 04/11/2026 | [Amazon Cognito](https://000141.awsfcaj.com/vi/) |
| 5 | Xem quy trình đưa image lên ECR, khai báo tác vụ và tạo ECS service. | 05/11/2026 | 05/11/2026 | [Amazon ECS](https://000016.awsfcaj.com/) |
| 6 | Xác định các bước trong quy trình cập nhật ứng dụng khi mã nguồn thay đổi. | 06/11/2026 | 06/11/2026 | [CI/CD for ECS](https://000017.awsfcaj.com/vi/) |

*Ngày học trong bảng là ước lượng theo tiến độ của tuần.*

### Kết quả đạt được tuần 6

- Phân biệt được phạm vi sử dụng của ba dịch vụ trong các bài bảo mật.
  - **Secrets Manager** lưu thông tin đăng nhập mà ứng dụng cần để kết nối với RDS.
  - **AWS KMS** quản lý khóa dùng để mã hóa dữ liệu, chẳng hạn tệp lưu trên S3.
  - **Amazon Cognito** xử lý việc đăng ký và đăng nhập của người dùng ứng dụng.
- Mô tả được quy trình đưa một ứng dụng đóng gói bằng Docker lên **Amazon ECS**.
  - Đẩy container image lên Amazon ECR và khai báo image trong task definition.
  - ECS sử dụng task definition để chạy tác vụ. ECS service duy trì số tác vụ theo cấu hình.
- Xác định được vị trí cần xem log khi quy trình CI/CD gặp lỗi ở bước đóng gói hoặc khi tác vụ mới khởi động trên ECS.
