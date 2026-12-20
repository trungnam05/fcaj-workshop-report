---
title: "Worklog Tuần 4"
date: 2026-10-19
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4

- Tìm hiểu cách điều chỉnh số lượng máy chủ và phân phối yêu cầu khi lượng truy cập thay đổi.
- Làm quen với cách chạy một hàm Lambda, đọc nhật ký và lựa chọn dịch vụ lưu trữ.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu cách mở rộng ứng dụng trên EC2<br>&emsp;+ Scalability và Elasticity<br>&emsp;+ Amazon EC2 Auto Scaling<br>&emsp;+ Elastic Load Balancing<br>- Tìm hiểu cách kiểm tra tình trạng máy chủ | 19/10/2026 | 19/10/2026 | [EC2 Auto Scaling](https://000006.awsfcaj.com/vi/) |
| 3 | - So sánh các cách chạy ứng dụng trên AWS<br>&emsp;+ Máy chủ Amazon EC2<br>&emsp;+ Container trên Amazon ECS và Amazon EKS<br>&emsp;+ AWS Fargate và AWS Lambda | 20/10/2026 | 20/10/2026 | [Lambda & EC2](https://000022.awsfcaj.com/vi/)<br>[AWS Lambda](https://000078.awsfcaj.com/vi/) |
| 4 | - Tìm hiểu quy trình tạo và chạy thử hàm Lambda<br>&emsp;+ Runtime và Handler<br>&emsp;+ Execution Role<br>&emsp;+ Biến môi trường và dữ liệu đầu vào<br>- Xem cách đọc kết quả trên CloudWatch Logs | 21/10/2026 | 21/10/2026 | [AWS Lambda](https://000078.awsfcaj.com/vi/)<br>[Amazon CloudWatch](https://000008.awsfcaj.com/vi/) |
| 5 | - Tìm hiểu các loại hình lưu trữ trên AWS<br>&emsp;+ Block Storage với Amazon EBS<br>&emsp;+ File Storage với Amazon EFS<br>&emsp;+ Object Storage với Amazon S3 | 22/10/2026 | 22/10/2026 | [Amazon EC2](https://000004.awsfcaj.com/vi/)<br>[Amazon S3](https://000057.awsfcaj.com/vi/) |
| 6 | - Tìm hiểu cách quản lý dữ liệu trong Amazon S3<br>&emsp;+ Tạo bucket, tải lên và tải xuống tệp<br>&emsp;+ Storage Classes và Lifecycle<br>&emsp;+ Versioning<br>- Tìm hiểu cách giới hạn truy cập vào bucket | 23/10/2026 | 23/10/2026 | [Amazon S3](https://000057.awsfcaj.com/vi/)<br>[S3 Security](https://000069.awsfcaj.com/vi/) |

### Kết quả đạt được tuần 4

- Phân biệt được **Scalability** và **Elasticity** qua ví dụ một trang web có lượng truy cập thay đổi trong ngày
  - Khi lượng truy cập tăng, có thể nâng cấu hình một máy chủ hoặc bổ sung thêm máy chủ để chia tải.
  - Khả năng co giãn thể hiện ở việc tăng tài nguyên vào giờ cao điểm và giảm bớt khi lượng truy cập trở lại bình thường.
- Hiểu ý nghĩa của ba thông số trong **EC2 Auto Scaling Group**
  - **Minimum Capacity** là số lượng máy chủ tối thiểu cần duy trì.
  - **Desired Capacity** là số lượng máy chủ mà nhóm đang hướng tới.
  - **Maximum Capacity** giới hạn số lượng máy chủ có thể tăng lên.
- Nắm được cách **Elastic Load Balancing** phân phối lưu lượng
  - **Application Load Balancer** có thể chuyển yêu cầu HTTP hoặc HTTPS theo tên miền và đường dẫn.
  - **Network Load Balancer** phù hợp với ứng dụng cần xử lý kết nối TCP hoặc UDP.
  - **Health Check** giúp bộ cân bằng tải xác định máy chủ nào đang phản hồi bình thường.
- So sánh được các cách triển khai ứng dụng
  - Với **EC2**, em chủ động cài đặt phần mềm và quản lý hệ điều hành trên máy chủ.
  - **ECS** và **EKS** giúp quản lý container. Khi dùng **Fargate**, em có thể chạy container mà không phải tự quản lý cụm máy chủ.
  - **Lambda** phù hợp với tác vụ chạy khi có yêu cầu hoặc khi một dịch vụ khác gửi dữ liệu đến.
- Hiểu được các thành phần của một hàm **AWS Lambda**
  - **Runtime** cung cấp môi trường chạy mã nguồn. **Handler** là hàm nhận dữ liệu và xử lý yêu cầu.
  - **Execution Role** quy định những tài nguyên mà hàm được phép truy cập.
  - **Environment Variables** cho phép thay đổi cấu hình như tên bucket mà không cần sửa mã nguồn.
- Biết cách đọc kết quả chạy thử trên **CloudWatch Logs**
  - **Request ID** giúp tìm các dòng nhật ký của cùng một lần gọi hàm.
  - **Duration** và **Max Memory Used** cho biết thời gian thực thi và mức bộ nhớ cao nhất được ghi nhận.
- Phân biệt được ba hình thức lưu trữ theo nhu cầu sử dụng
  - **EBS** cung cấp ổ đĩa cho EC2.
  - **EFS** cho phép nhiều máy chủ cùng truy cập một hệ thống tệp.
  - **S3** lưu dữ liệu dưới dạng đối tượng trong bucket, phù hợp với hình ảnh, tài liệu và tệp của trang web tĩnh.
- Hiểu cách quản lý và bảo vệ dữ liệu trên **Amazon S3**
  - **Versioning** giúp khôi phục phiên bản trước khi một tệp bị ghi đè.
  - **Lifecycle** cho phép chuyển dữ liệu ít truy cập sang lớp lưu trữ khác hoặc xóa khi hết thời gian cần giữ.
  - **Block Public Access** giúp hạn chế việc vô tình công khai dữ liệu. **Bucket Policy** quy định ai được thực hiện những thao tác nào trên bucket và các đối tượng bên trong.
