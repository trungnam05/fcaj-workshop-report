---
title: "Worklog Tuần 7"
date: 2026-11-09
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7

- Tìm hiểu cách giao diện Book Store gọi API Gateway và Lambda.
- Phân tích quá trình tiếp nhận, thông báo và xử lý đơn hàng.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Đọc ví dụ Lambda nhận sự kiện từ S3 và ghi dữ liệu vào DynamoDB. | 09/11/2026 | 09/11/2026 | [Lambda & DynamoDB](https://000078.awsfcaj.com/vi/) |
| 3 | Tìm hiểu cách giao diện gọi API để truy cập dữ liệu thông qua Lambda. | 10/11/2026 | 10/11/2026 | [API Gateway](https://000079.awsfcaj.com/vi/) |
| 4 | Xem cách mô tả tài nguyên serverless trong mẫu triển khai. | 11/11/2026 | 11/11/2026 | [AWS SAM](https://000080.awsfcaj.com/vi/) |
| 5 | Phân tích các bước đặt hàng và xử lý đơn hàng trong Book Store. | 12/11/2026 | 12/11/2026 | [SQS & SNS](https://000083.awsfcaj.com/vi/) |
| 6 | Tìm hiểu cách kiểm tra log Lambda và truy vết yêu cầu. | 13/11/2026 | 13/11/2026 | [CloudWatch & X-Ray](https://000085.awsfcaj.com/) |

*Ngày học trong bảng là ước lượng theo tiến độ của tuần.*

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
