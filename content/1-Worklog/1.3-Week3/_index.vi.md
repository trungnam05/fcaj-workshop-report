---
title: "Worklog Tuần 3"
date: 2026-10-12
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3

- Xác định đường đi của lưu lượng mạng trong Amazon VPC.
- Phân biệt kết nối quản trị máy chủ với kết nối từ ứng dụng đến MySQL.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Xác định vị trí các subnet trong sơ đồ VPC. | 12/10/2026 | 12/10/2026 | [Amazon VPC](https://000003.awsfcaj.com/) |
| 3 | Lần theo tuyến từ public subnet đến Internet Gateway. | 13/10/2026 | 13/10/2026 | [Amazon VPC](https://000003.awsfcaj.com/) |
| 4 | Xem cách giới hạn nguồn được phép kết nối SSH vào EC2. | 14/10/2026 | 14/10/2026 | [Amazon EC2](https://000004.awsfcaj.com/vi/) |
| 5 | Tìm hiểu DB subnet group, endpoint và Security Group của RDS. | 15/10/2026 | 15/10/2026 | [Amazon RDS](https://000005.awsfcaj.com/vi/) |
| 6 | Tìm hiểu cách tra cứu thông tin tài nguyên bằng dòng lệnh. | 16/10/2026 | 16/10/2026 | [AWS CLI](https://000011.awsfcaj.com/) |

*Ngày học trong bảng là ước lượng theo tiến độ của tuần.*

### Kết quả đạt được tuần 3

- Xác định được vai trò của từng thành phần trên sơ đồ **Amazon VPC**.
  - VPC xác định phạm vi mạng riêng trong một Region. Mỗi subnet nằm trong một Availability Zone.
  - Bảng định tuyến xác định đích tiếp theo của lưu lượng. Trong ví dụ public subnet, tuyến ra Internet trỏ đến Internet Gateway.
- Tách được hai kết nối trong mô hình **EC2 và RDS**.
  - **Máy cá nhân → EC2** dùng SSH qua cổng TCP 22. Cần kiểm tra địa chỉ máy, nguồn truy cập và khóa đăng nhập.
  - **EC2 → RDS** dùng endpoint MySQL và cổng TCP 3306 trong bài lab. Security Group của RDS cần cho phép kết nối từ phía ứng dụng.
- Phân biệt được **DB subnet group** xác định các subnet RDS có thể sử dụng và **Security Group** quy định lưu lượng được phép truy cập.
