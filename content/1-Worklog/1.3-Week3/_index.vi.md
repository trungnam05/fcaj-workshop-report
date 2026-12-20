---
title: "Worklog Tuần 3"
date: 2026-10-12
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3

- Tìm hiểu cách lưu lượng mạng đi qua các subnet trong Amazon VPC.
- Nắm được cách kết nối SSH đến EC2 và cách ứng dụng trên EC2 truy cập MySQL trên Amazon RDS.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Bắt đầu dự kiến | Hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Đọc sơ đồ Amazon VPC<br> + CIDR của VPC và từng subnet<br> + Public Subnet và Private Subnet | 12/10/2026 | 12/10/2026 | [Amazon VPC](https://000003.awsfcaj.com/) |
| 3 | - Tìm hiểu cách định tuyến trong VPC<br> + Route Table<br> + Internet Gateway<br>- Lần theo đường đi từ public subnet ra Internet | 13/10/2026 | 13/10/2026 | [Amazon VPC](https://000003.awsfcaj.com/) |
| 4 | - Tìm hiểu Security Group của EC2<br> + Inbound Rule và Outbound Rule<br> + Giới hạn địa chỉ IP được kết nối SSH qua cổng 22 | 14/10/2026 | 14/10/2026 | [Amazon EC2](https://000004.awsfcaj.com/vi/) |
| 5 | - Tìm hiểu kết nối từ EC2 đến Amazon RDS<br> + DB Subnet Group<br> + MySQL endpoint và cổng 3306<br> + Nguồn truy cập trong Security Group của RDS | 15/10/2026 | 15/10/2026 | [Amazon RDS](https://000005.awsfcaj.com/vi/) |
| 6 | - Tìm hiểu AWS CLI<br> + Cấu hình Region và profile<br>- Đọc kết quả truy vấn thông tin máy EC2 | 16/10/2026 | 16/10/2026 | [AWS CLI](https://000011.awsfcaj.com/) |

### Kết quả đạt được tuần 3

- Xác định được vai trò của từng thành phần trên sơ đồ **Amazon VPC**.
  - VPC xác định phạm vi mạng riêng trong một Region. Mỗi subnet nằm trong một Availability Zone.
  - Bảng định tuyến xác định đích tiếp theo của lưu lượng. Trong ví dụ public subnet, tuyến ra Internet trỏ đến Internet Gateway.
- Tách được hai kết nối trong mô hình **EC2 và RDS**.
  - **Máy cá nhân → EC2** dùng SSH qua cổng TCP 22. Cần kiểm tra địa chỉ máy, nguồn truy cập và khóa đăng nhập.
  - **EC2 → RDS** dùng endpoint MySQL và cổng TCP 3306 trong bài lab. Security Group của RDS cần cho phép kết nối từ phía ứng dụng.
- Phân biệt được **DB subnet group** xác định các subnet RDS có thể sử dụng và **Security Group** quy định lưu lượng được phép truy cập.
