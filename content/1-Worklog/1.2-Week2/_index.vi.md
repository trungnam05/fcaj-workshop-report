---
title: "Worklog Tuần 2"
date: 2026-10-05
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2

- Làm quen với các thành phần chính của AWS Identity and Access Management (IAM).
- Nắm được cách khởi tạo EC2 instance và cấp quyền cho ứng dụng chạy trên EC2 bằng IAM Role.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Bắt đầu dự kiến | Hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu AWS Identity and Access Management (IAM)<br> + IAM User và User Group<br> + Quyền người dùng nhận từ nhóm | 05/10/2026 | 05/10/2026 | [AWS IAM](https://000002.awsfcaj.com/vi/) |
| 3 | - Đọc một IAM Policy mẫu<br> + Effect, Action và Resource<br> + Phạm vi của Allow và Deny<br>- Xác định thao tác được phép trên từng tài nguyên | 06/10/2026 | 06/10/2026 | [AWS IAM](https://000002.awsfcaj.com/vi/) |
| 4 | - Tìm hiểu Amazon EC2<br> + Amazon Machine Image (AMI)<br> + Instance Type<br> + Key Pair và Security Group | 07/10/2026 | 07/10/2026 | [Amazon EC2](https://000004.awsfcaj.com/vi/) |
| 5 | - Tìm hiểu IAM Role cho EC2<br> + Quyền truy cập S3 của ứng dụng<br> + Thông tin xác thực tạm thời<br>- Lần theo cách ứng dụng đọc một tệp từ S3 | 08/10/2026 | 08/10/2026 | [IAM Role for EC2](https://000048.awsfcaj.com/vi/) |
| 6 | - So sánh hai cách lưu trữ website<br> + Tệp HTML, CSS và JavaScript trên S3<br> + Ứng dụng có máy chủ xử lý yêu cầu trên EC2 | 09/10/2026 | 09/10/2026 | [Amazon S3](https://000057.awsfcaj.com/vi/) |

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
