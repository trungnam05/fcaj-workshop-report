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

<table class="study-week">
<thead><tr><th scope="col">Thứ</th><th scope="col">Công việc</th><th scope="col">Từ ngày</th><th scope="col">Đến ngày</th><th scope="col">Nguồn tài liệu</th></tr></thead>
<tbody>
<tr><td rowspan="5">2–6</td><td>Đọc ví dụ Lambda nhận sự kiện từ S3 và ghi dữ liệu vào DynamoDB.</td><td rowspan="5">09/11/2026</td><td rowspan="5">13/11/2026</td><td><a href="https://000078.awsfcaj.com/vi/">Lambda &amp; DynamoDB</a></td></tr>
<tr><td>Tìm hiểu cách giao diện gọi API để truy cập dữ liệu thông qua Lambda.</td><td><a href="https://000079.awsfcaj.com/vi/">API Gateway</a></td></tr>
<tr><td>Xem cách mô tả tài nguyên serverless trong mẫu triển khai.</td><td><a href="https://000080.awsfcaj.com/vi/">AWS SAM</a></td></tr>
<tr><td>Phân tích các bước đặt hàng và xử lý đơn hàng trong Book Store.</td><td><a href="https://000083.awsfcaj.com/vi/">SQS &amp; SNS</a></td></tr>
<tr><td>Tìm hiểu cách kiểm tra log Lambda và truy vết yêu cầu.</td><td><a href="https://000085.awsfcaj.com/">CloudWatch &amp; X-Ray</a></td></tr>
</tbody>
</table>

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
