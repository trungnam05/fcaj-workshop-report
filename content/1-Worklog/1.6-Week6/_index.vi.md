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

<table class="study-week">
<thead><tr><th scope="col">Thứ</th><th scope="col">Công việc</th><th scope="col">Từ ngày</th><th scope="col">Đến ngày</th><th scope="col">Nguồn tài liệu</th></tr></thead>
<tbody>
<tr><td rowspan="5">2–6</td><td>Đọc ví dụ quản lý thông tin đăng nhập RDS cho ứng dụng chạy trên Fargate.</td><td rowspan="5">02/11/2026</td><td rowspan="5">06/11/2026</td><td><a href="https://000096.awsfcaj.com/">Secrets Manager</a></td></tr>
<tr><td>Tìm hiểu cách sử dụng khóa KMS để mã hóa đối tượng S3.</td><td><a href="https://000033.awsfcaj.com/vi/">AWS KMS</a></td></tr>
<tr><td>Tìm hiểu cách ứng dụng xác thực người dùng với Cognito.</td><td><a href="https://000141.awsfcaj.com/vi/">Amazon Cognito</a></td></tr>
<tr><td>Xem quy trình đưa image lên ECR, khai báo tác vụ và tạo ECS service.</td><td><a href="https://000016.awsfcaj.com/">Amazon ECS</a></td></tr>
<tr><td>Xác định các bước trong quy trình cập nhật ứng dụng khi mã nguồn thay đổi.</td><td><a href="https://000017.awsfcaj.com/vi/">CI/CD for ECS</a></td></tr>
</tbody>
</table>

### Kết quả đạt được tuần 6

- Phân biệt được phạm vi sử dụng của ba dịch vụ trong các bài bảo mật.
  - **Secrets Manager** lưu thông tin đăng nhập mà ứng dụng cần để kết nối với RDS.
  - **AWS KMS** quản lý khóa dùng để mã hóa dữ liệu, chẳng hạn tệp lưu trên S3.
  - **Amazon Cognito** xử lý việc đăng ký và đăng nhập của người dùng ứng dụng.
- Mô tả được quy trình đưa một ứng dụng đóng gói bằng Docker lên **Amazon ECS**.
  - Đẩy container image lên Amazon ECR và khai báo image trong task definition.
  - ECS sử dụng task definition để chạy tác vụ. ECS service duy trì số tác vụ theo cấu hình.
- Xác định được vị trí cần xem log khi quy trình CI/CD gặp lỗi ở bước đóng gói hoặc khi tác vụ mới khởi động trên ECS.
