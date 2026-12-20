---
title: "Worklog Tuần 8"
date: 2026-11-16
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8

- Biết cách theo dõi hoạt động của ứng dụng và gửi thông báo khi phát sinh lỗi.
- Tìm hiểu cách lập dự toán, đánh giá kiến trúc và triển khai tài nguyên từ mã nguồn.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu các thành phần của Amazon CloudWatch<br>&emsp;+ Metrics và Dimensions<br>&emsp;+ Log Group và Log Stream<br>&emsp;+ Log Retention<br>&emsp;+ Dashboard<br>- Tìm hiểu cách đọc nhật ký của một hàm Lambda | 16/11/2026 | 16/11/2026 | [Amazon CloudWatch](https://000008.awsfcaj.com/vi/)<br>[CloudWatch & X-Ray](https://000085.awsfcaj.com/vi/) |
| 3 | - Tìm hiểu cách thiết lập cảnh báo lỗi qua email<br>&emsp;+ Tạo Metric Filter từ nhật ký<br>&emsp;+ Chọn ngưỡng và thời gian đánh giá<br>&emsp;+ Thiết lập CloudWatch Alarm<br>&emsp;+ Đăng ký email nhận thông báo từ SNS | 17/11/2026 | 17/11/2026 | [Amazon CloudWatch](https://000008.awsfcaj.com/vi/)<br>[SQS & SNS](https://000077.awsfcaj.com/vi/) |
| 4 | - Tìm hiểu cách dự toán và theo dõi chi phí AWS<br>&emsp;+ Chọn Region và dịch vụ<br>&emsp;+ Ước tính số yêu cầu, dung lượng lưu trữ và lưu lượng mạng<br>&emsp;+ Lập dự toán bằng AWS Pricing Calculator<br>- Xem cách đặt ngân sách và theo dõi chi phí thực tế | 18/11/2026 | 18/11/2026 | [AWS Pricing Calculator](https://calculator.aws/)<br>[AWS Budgets](https://000007.awsfcaj.com/vi/) |
| 5 | - Tìm hiểu AWS Well-Architected Framework<br>&emsp;+ Sáu trụ cột của kiến trúc AWS<br>&emsp;+ Khả năng phục hồi khi có lỗi<br>&emsp;+ Hiệu năng và chi phí vận hành<br>- Xem cách theo dõi một yêu cầu qua nhiều dịch vụ với AWS X-Ray | 19/11/2026 | 19/11/2026 | [Well-Architected](https://aws.amazon.com/architecture/well-architected/)<br>[CloudWatch & X-Ray](https://000085.awsfcaj.com/vi/) |
| 6 | - Tìm hiểu Infrastructure as Code<br>&emsp;+ AWS CloudFormation<br>&emsp;+ AWS SAM<br>&emsp;+ AWS CDK với TypeScript<br>- So sánh việc tạo tài nguyên trên Console với triển khai bằng mã nguồn | 20/11/2026 | 20/11/2026 | [AWS CDK](https://docs.aws.amazon.com/cdk/v2/guide/home.html)<br>[AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html) |

### Kết quả đạt được tuần 8

- Phân biệt được các loại thông tin có thể theo dõi trên **Amazon CloudWatch**
  - **Metrics** cho biết số lần gọi hàm, số lần phát sinh lỗi và thời gian thực thi trong từng khoảng thời gian.
  - **Dimensions** giúp xem chỉ số của một tài nguyên cụ thể, chẳng hạn tên hàm Lambda.
  - **Logs** ghi lại nội dung chi tiết trong quá trình xử lý. Khi thấy số lỗi tăng, em có thể mở nhật ký ở cùng thời điểm để tìm nguyên nhân.
  - **Dashboard** cho phép đặt nhiều biểu đồ cạnh nhau để so sánh lượng yêu cầu, số lỗi và thời gian phản hồi.
- Biết cách tìm thông tin của một lần chạy hàm trong **CloudWatch Logs**
  - Chọn **Log Group** của hàm cần kiểm tra và giới hạn khoảng thời gian tìm kiếm.
  - Mở **Log Stream** phù hợp hoặc tìm theo mã yêu cầu để đọc các dòng nhật ký liên quan.
  - Thiết lập **Log Retention** theo thời gian cần tra cứu để hạn chế chi phí lưu trữ nhật ký cũ.
- Hiểu cách tạo chỉ số từ nội dung nhật ký bằng **Metric Filter**
  - Chọn một cụm từ nhận diện lỗi mà ứng dụng ghi ra khi xử lý thất bại.
  - Thử mẫu lọc với cả dòng báo lỗi và dòng xử lý thành công để tránh đếm nhầm.
  - Mỗi dòng phù hợp có thể đóng góp một đơn vị vào chỉ số. Tổng giá trị trong một khoảng thời gian cho biết số lần lỗi được ghi nhận.
- Nắm được cách phối hợp **CloudWatch Alarm và Amazon SNS**
  - Chọn chỉ số cần theo dõi, ngưỡng cảnh báo và số khoảng thời gian dùng để đánh giá.
  - **OK** cho biết chỉ số đang nằm trong giới hạn. **ALARM** cho biết điều kiện cảnh báo đã được thỏa mãn. **INSUFFICIENT_DATA** cho biết chưa đủ dữ liệu để đánh giá.
  - Khi cảnh báo chuyển trạng thái, CloudWatch có thể gửi thông báo đến **SNS Topic** đã cấu hình.
  - Người nhận cần xác nhận đăng ký email. Khi kiểm tra, em cần đối chiếu lịch sử cảnh báo và thư thực tế trong hộp thư.
- Biết cách sử dụng **AWS Pricing Calculator** để ước tính chi phí cho một ứng dụng nhỏ
  - Với **Lambda**, cần ước tính số lần gọi, dung lượng bộ nhớ và thời gian thực thi trung bình.
  - Với **API Gateway**, cần xác định loại API và lưu lượng yêu cầu dự kiến.
  - Với **CloudWatch Logs**, cần quan tâm đến lượng nhật ký ghi vào và thời gian lưu trữ.
  - Khi thay đổi số người dùng dự kiến, em có thể so sánh hai bảng dự toán để xem dịch vụ nào làm chi phí tăng nhiều nhất.
- Phân biệt được việc lập **dự toán**, theo dõi chi phí đã phát sinh bằng **Cost Explorer** và đặt ngưỡng ngân sách qua **AWS Budgets**.
- Hiểu ý nghĩa của **sáu trụ cột trong AWS Well-Architected Framework**
  - **Vận hành hiệu quả** giúp phát hiện vấn đề và cải thiện cách vận hành ứng dụng.
  - **Bảo mật** tập trung vào việc bảo vệ dữ liệu và kiểm soát quyền truy cập.
  - **Độ tin cậy** đề cập đến khả năng duy trì hoạt động và phục hồi sau sự cố.
  - **Hiệu quả về hiệu năng** giúp lựa chọn tài nguyên phù hợp với nhu cầu xử lý.
  - **Tối ưu chi phí** giúp nhận ra khoản chi chưa cần thiết và điều chỉnh mức sử dụng.
  - **Tính bền vững** hướng đến sử dụng tài nguyên hiệu quả và giảm tác động đến môi trường.
- Hiểu cách **AWS X-Ray** thể hiện thời gian xử lý ở từng bước của một yêu cầu. Khi ứng dụng phản hồi chậm, em có thể xem bước nào chiếm nhiều thời gian trước khi đọc nhật ký của dịch vụ đó.
- Phân biệt được các công cụ triển khai **Infrastructure as Code**
  - **CloudFormation** mô tả tài nguyên bằng mẫu YAML hoặc JSON và quản lý các tài nguyên liên quan trong một Stack.
  - **AWS SAM** giúp mô tả ngắn gọn các thành phần thường gặp trong ứng dụng serverless như Lambda và API.
  - **AWS CDK** cho phép dùng TypeScript để mô tả hạ tầng. Các Construct được tổ chức trong Stack và có thể chuyển thành mẫu CloudFormation.
- Biết mục đích của các lệnh **CDK CLI** cơ bản
  - `cdk synth` tạo mẫu CloudFormation từ mã nguồn.
  - `cdk diff` hiển thị những thay đổi dự kiến để kiểm tra trước khi triển khai.
  - `cdk deploy` triển khai Stack lên tài khoản AWS đã chọn.
