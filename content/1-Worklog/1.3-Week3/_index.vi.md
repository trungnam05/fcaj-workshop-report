---
title: "Worklog Tuần 3"
date: 2026-10-12
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3

- Hiểu cách tổ chức hạ tầng AWS và lựa chọn khu vực triển khai ứng dụng.
- Tìm hiểu cách chia mạng, định tuyến và kiểm soát truy cập trong Amazon VPC.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu hạ tầng toàn cầu của AWS<br>&emsp;+ Region<br>&emsp;+ Availability Zone<br>&emsp;+ Edge Location<br>- Tìm hiểu các tiêu chí lựa chọn Region | 12/10/2026 | 12/10/2026 | [Amazon VPC](https://000003.awsfcaj.com/vi/)<br>[Amazon EC2](https://000004.awsfcaj.com/vi/) |
| 3 | - Tìm hiểu các thành phần của Amazon VPC<br>&emsp;+ Dải địa chỉ CIDR<br>&emsp;+ Public Subnet và Private Subnet<br>&emsp;+ Route Table | 13/10/2026 | 13/10/2026 | [Amazon VPC](https://000003.awsfcaj.com/vi/) |
| 4 | - Tìm hiểu cách kết nối VPC với Internet<br>&emsp;+ Internet Gateway<br>&emsp;+ NAT Gateway<br>&emsp;+ Đường đi của lưu lượng từ từng loại subnet<br>- Xem cách bố trí subnet trên hai Availability Zone | 14/10/2026 | 14/10/2026 | [Amazon VPC](https://000003.awsfcaj.com/vi/) |
| 5 | - So sánh các cách kiểm soát truy cập mạng<br>&emsp;+ Security Group<br>&emsp;+ Network ACL<br>&emsp;+ Quy tắc cho lưu lượng vào và ra<br>- Tìm hiểu điều kiện kết nối SSH đến EC2 | 15/10/2026 | 15/10/2026 | [Amazon VPC](https://000003.awsfcaj.com/vi/)<br>[Amazon EC2](https://000004.awsfcaj.com/vi/) |
| 6 | - Làm quen với AWS CLI và AWS CloudShell<br>&emsp;+ Kiểm tra danh tính đang sử dụng<br>&emsp;+ Xem danh sách máy chủ EC2<br>&emsp;+ Liệt kê các S3 Bucket | 16/10/2026 | 16/10/2026 | [AWS CLI](https://000011.awsfcaj.com/vi/)<br>[AWS CloudShell](https://docs.aws.amazon.com/cloudshell/latest/userguide/welcome.html) |

### Kết quả đạt được tuần 3

- Phân biệt được các thành phần trong **hạ tầng toàn cầu của AWS**
  - **Region** là khu vực địa lý nơi AWS cung cấp các dịch vụ.
  - Mỗi Region có nhiều **Availability Zone (AZ)**. Phân bố máy chủ trên nhiều AZ giúp ứng dụng duy trì hoạt động khi một AZ gặp sự cố.
  - **Edge Location** giúp phân phối nội dung đến gần người dùng hơn.
- Biết cách lựa chọn **Region** dựa trên vị trí người dùng, chi phí, dịch vụ sẵn có và yêu cầu về nơi lưu trữ dữ liệu.
- Hiểu cách chia mạng trong **Amazon VPC**
  - **CIDR** xác định dải địa chỉ IP của VPC. Mỗi subnet sử dụng một phần riêng trong dải này.
  - Với VPC có dải mạng `10.0.0.0/16`, em có thể dành `10.0.1.0/24` cho máy chủ web và `10.0.2.0/24` cho cơ sở dữ liệu.
  - Mỗi subnet thuộc một AZ. Khi triển khai ở AZ thứ hai, em cần chọn dải địa chỉ khác cho các subnet tương ứng.
- Phân biệt được **Public Subnet và Private Subnet** qua bảng định tuyến
  - **Public Subnet** có đường đi trực tiếp đến Internet Gateway. Với IPv4, máy chủ còn cần địa chỉ IP công khai và quy tắc truy cập phù hợp.
  - Máy chủ trong **Private Subnet** có thể dùng NAT Gateway công khai để tải bản cập nhật từ Internet.
- Hiểu cách kiểm soát lưu lượng truy cập ở hai cấp
  - **Security Group** áp dụng cho giao diện mạng và tự cho phép lưu lượng phản hồi của kết nối đã được chấp nhận.
  - **Network ACL** áp dụng cho subnet. Cần kiểm tra riêng quy tắc chiều vào và chiều ra, kể cả lưu lượng phản hồi.
- Biết những thông tin cần kiểm tra khi **kết nối SSH** từ máy cá nhân đến EC2 qua Internet, gồm địa chỉ IP, đường định tuyến, quyền truy cập cổng 22 và khóa đăng nhập.
- Làm quen với các lệnh **AWS CLI** trên **CloudShell**
  - `aws sts get-caller-identity` cho biết tài khoản và danh tính đang sử dụng.
  - `aws ec2 describe-instances` hiển thị thông tin máy chủ trong Region đang chọn.
  - `aws s3 ls` liệt kê các bucket của tài khoản khi có đủ quyền.
