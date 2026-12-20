---
title: "Worklog Tuần 7"
date: 2026-11-09
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7

- Tìm hiểu cách ứng dụng Book Store gửi yêu cầu đến Lambda qua API Gateway.
- Nắm được vai trò của Amazon SQS và Amazon SNS trong quá trình xử lý đơn hàng và gửi thông báo.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Bắt đầu dự kiến | Hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu AWS Lambda qua ví dụ xử lý tệp<br> + Sự kiện tạo đối tượng trên S3<br> + Dữ liệu đầu vào của Lambda<br> + Ghi kết quả vào DynamoDB | 09/11/2026 | 09/11/2026 | [Lambda & DynamoDB](https://000078.awsfcaj.com/vi/) |
| 3 | - Tìm hiểu Amazon API Gateway<br> + Resource và HTTP Method<br> + Tích hợp với Lambda<br>- Lần theo yêu cầu từ giao diện đến DynamoDB | 10/11/2026 | 10/11/2026 | [API Gateway](https://000079.awsfcaj.com/vi/) |
| 4 | - Tìm hiểu cách Book Store tiếp nhận đơn hàng<br> + Yêu cầu POST /books/order<br> + Đưa đơn vào hàng đợi SQS<br> + Gửi thông báo đơn mới qua SNS | 11/11/2026 | 11/11/2026 | [SQS & SNS](https://000083.awsfcaj.com/vi/) |
| 5 | - Phân tích cách xử lý đơn đang chờ<br> + Đọc đơn qua GET /books/order<br> + Lưu đơn đã xử lý vào DynamoDB<br> + Xóa tin tương ứng khỏi SQS | 12/11/2026 | 12/11/2026 | [SQS & SNS](https://000083.awsfcaj.com/vi/) |
| 6 | - Tìm hiểu cách theo dõi yêu cầu serverless<br> + Log của từng lần gọi Lambda<br> + Thời gian xử lý từng bước trên AWS X-Ray | 13/11/2026 | 13/11/2026 | [CloudWatch & X-Ray](https://000085.awsfcaj.com/) |

### Kết quả đạt được tuần 7

- Xác định được hai cách kích hoạt **AWS Lambda** trong chuỗi bài serverless.
  - Hàm xử lý tệp nhận sự kiện từ Amazon S3.
  - Hàm xử lý yêu cầu từ giao diện được gọi thông qua API Gateway.
- Mô tả được luồng đặt hàng trong **Book Store** từ lúc người dùng chọn Checkout đến khi quản trị viên xử lý xong.
  - `POST /books/order` đưa đơn vào hàng đợi SQS và gửi thông báo qua SNS.
  - `GET /books/order` lấy các đơn đang chờ từ SQS và các đơn đã xử lý từ DynamoDB.
  - Khi quản trị viên chọn Handle, hệ thống lưu đơn vào DynamoDB rồi xóa tin tương ứng khỏi hàng đợi.
- Phân biệt được thời điểm **tiếp nhận đơn** và **hoàn tất xử lý**. Thông báo đơn mới được gửi ngay từ bước tiếp nhận.
- Biết cách dùng CloudWatch để kiểm tra log của từng hàm và X-Ray để theo dõi một yêu cầu qua các dịch vụ.
