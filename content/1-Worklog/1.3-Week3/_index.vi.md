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

<table class="study-week">
<thead><tr><th scope="col">Thứ</th><th scope="col">Công việc</th><th scope="col">Từ ngày</th><th scope="col">Đến ngày</th><th scope="col">Nguồn tài liệu</th></tr></thead>
<tbody>
<tr><td rowspan="4">2–6</td><td>Đọc sơ đồ VPC, subnet, bảng định tuyến và Internet Gateway.</td><td rowspan="4">12/10/2026</td><td rowspan="4">16/10/2026</td><td><a href="https://000003.awsfcaj.com/">Amazon VPC</a></td></tr>
<tr><td>Xem cách giới hạn nguồn được phép kết nối SSH vào EC2.</td><td><a href="https://000004.awsfcaj.com/vi/">Amazon EC2</a></td></tr>
<tr><td>Tìm hiểu DB subnet group, endpoint và Security Group của RDS.</td><td><a href="https://000005.awsfcaj.com/vi/">Amazon RDS</a></td></tr>
<tr><td>Tìm hiểu cách tra cứu thông tin tài nguyên bằng dòng lệnh.</td><td><a href="https://000011.awsfcaj.com/">AWS CLI</a></td></tr>
</tbody>
</table>

### Kết quả đạt được tuần 3

- Xác định được vai trò của từng thành phần trên sơ đồ **Amazon VPC**.
  - VPC xác định phạm vi mạng riêng trong một Region. Mỗi subnet nằm trong một Availability Zone.
  - Bảng định tuyến xác định đích tiếp theo của lưu lượng. Trong ví dụ public subnet, tuyến ra Internet trỏ đến Internet Gateway.
- Tách được hai kết nối trong mô hình **EC2 và RDS**.
  - **Máy cá nhân → EC2** dùng SSH qua cổng TCP 22. Cần kiểm tra địa chỉ máy, nguồn truy cập và khóa đăng nhập.
  - **EC2 → RDS** dùng endpoint MySQL và cổng TCP 3306 trong bài lab. Security Group của RDS cần cho phép kết nối từ phía ứng dụng.
- Phân biệt được **DB subnet group** xác định các subnet RDS có thể sử dụng và **Security Group** quy định lưu lượng được phép truy cập.
