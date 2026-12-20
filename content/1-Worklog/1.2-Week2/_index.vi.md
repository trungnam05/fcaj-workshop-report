---
title: "Worklog Tuần 2"
date: 2026-10-05
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2

- Tìm hiểu lợi ích của điện toán đám mây và cách theo dõi chi phí sử dụng AWS.
- Làm quen với cách cấp quyền truy cập và các bước khởi tạo máy chủ EC2.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu về điện toán đám mây<br>&emsp;+ Sáu lợi ích của điện toán đám mây<br>&emsp;+ Mô hình chia sẻ trách nhiệm giữa AWS và khách hàng | 05/10/2026 | 05/10/2026 | [Cloud Computing](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/six-advantages-of-cloud-computing.html)<br>[Shared Responsibility](https://aws.amazon.com/compliance/shared-responsibility-model/) |
| 3 | - Tìm hiểu các công cụ quản lý chi phí AWS<br>&emsp;+ AWS Billing and Cost Management<br>&emsp;+ AWS Cost Explorer<br>&emsp;+ AWS Budgets<br>- Tìm hiểu cách thiết lập cảnh báo chi phí qua email | 06/10/2026 | 06/10/2026 | [AWS Budgets](https://000007.awsfcaj.com/vi/) |
| 4 | - Tìm hiểu các thành phần của AWS IAM<br>&emsp;+ IAM User<br>&emsp;+ IAM Group<br>&emsp;+ IAM Role<br>&emsp;+ IAM Policy<br>- Tìm hiểu nguyên tắc cấp quyền tối thiểu | 07/10/2026 | 07/10/2026 | [AWS IAM](https://000002.awsfcaj.com/vi/) |
| 5 | - Tìm hiểu dịch vụ máy chủ ảo Amazon EC2<br>&emsp;+ Amazon Machine Image (AMI)<br>&emsp;+ Các loại EC2 Instance<br>&emsp;+ Các hình thức tính phí | 08/10/2026 | 08/10/2026 | [Amazon EC2](https://000004.awsfcaj.com/vi/) |
| 6 | - Tìm hiểu các bước khởi tạo và quản lý máy chủ EC2<br>&emsp;+ Chọn Key Pair và cấu hình Security Group<br>&emsp;+ Kết nối SSH<br>&emsp;+ Gắn ổ đĩa EBS và cấp quyền qua IAM Role<br>- Phân biệt Stop và Terminate | 09/10/2026 | 09/10/2026 | [Amazon EC2](https://000004.awsfcaj.com/vi/)<br>[IAM Role for EC2](https://000048.awsfcaj.com/vi/) |

### Kết quả đạt được tuần 2

- Nắm được **6 lợi ích của điện toán đám mây**
  - Chuyển chi phí đầu tư ban đầu sang chi phí theo mức sử dụng.
  - Tiết kiệm chi phí nhờ lợi thế kinh tế theo quy mô.
  - Giảm rủi ro khi dự đoán nhu cầu tài nguyên.
  - Tăng tốc độ triển khai và khả năng thích ứng.
  - Giảm công việc vận hành trung tâm dữ liệu.
  - Dễ dàng triển khai ứng dụng trên phạm vi toàn cầu.
- Hiểu được mô hình **AWS Shared Responsibility Model**
  - AWS chịu trách nhiệm bảo vệ cơ sở hạ tầng vật lý, phần cứng và lớp ảo hóa.
  - Khách hàng chịu trách nhiệm quản lý dữ liệu, phân quyền truy cập và cấu hình bảo mật tài nguyên.
- Phân biệt được chức năng của các công cụ quản lý chi phí AWS
  - **Billing and Cost Management** cho phép kiểm tra hóa đơn và số dư AWS Credits.
  - **Cost Explorer** giúp theo dõi, phân tích chi phí theo từng dịch vụ và khoảng thời gian.
  - **AWS Budgets** cho phép thiết lập ngân sách và cảnh báo qua email khi chi phí thực tế hoặc dự báo vượt ngưỡng đã đặt.
- Hiểu được cơ chế quản lý quyền truy cập thông qua **AWS IAM**
  - **IAM User** đại diện cho một danh tính trong tài khoản AWS.
  - **IAM Group** tập hợp các IAM User có chung nhu cầu phân quyền.
  - **IAM Role** cho phép người dùng hoặc dịch vụ AWS nhận quyền truy cập tạm thời.
  - **IAM Policy** quy định các hành động được phép hoặc bị từ chối trên tài nguyên.
  - Nguyên tắc **Least Privilege** yêu cầu chỉ cấp những quyền cần thiết để thực hiện nhiệm vụ.
- Nắm được các thành phần cần thiết khi khởi tạo **Amazon EC2**
  - **AMI** xác định hệ điều hành và phần mềm ban đầu của máy chủ.
  - **Instance Type** xác định cấu hình CPU, RAM và khả năng kết nối mạng.
  - **Key Pair** dùng để xác thực khi kết nối SSH.
  - **Security Group** kiểm soát lưu lượng truy cập vào và ra khỏi máy chủ.
  - **EBS Volume** cung cấp không gian lưu trữ dữ liệu cho EC2.
- Phân biệt được các hình thức tính phí EC2 gồm **On-Demand, Reserved Instances, Savings Plans và Spot Instances**, từ đó xác định trường hợp sử dụng phù hợp với từng hình thức.
- Hiểu được sự khác nhau giữa **Stop và Terminate** đối với EC2. Khi dừng máy chủ, ổ đĩa EBS vẫn có thể phát sinh chi phí lưu trữ. Vì vậy, sau mỗi bài thực hành, em cần kiểm tra và dọn dẹp những tài nguyên không còn sử dụng.
