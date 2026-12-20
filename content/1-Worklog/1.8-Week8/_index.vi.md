---
title: "Worklog Tuần 8"
date: 2026-11-16
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8

- Làm quen với kiến trúc ứng dụng chat serverless trong First Cloud Journey.
- Tìm hiểu cách kết hợp CloudWatch và X-Ray để tìm nguyên nhân khiến yêu cầu phản hồi chậm.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Bắt đầu dự kiến | Hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu kiến trúc Serverless Chat<br> + Lưu giao diện trên Amazon S3<br> + Phân phối nội dung qua CloudFront | 16/11/2026 | 16/11/2026 | [Serverless chat](https://000117.awsfcaj.com/) |
| 3 | - Tìm hiểu cách người dùng truy cập ứng dụng chat<br> + Đăng nhập bằng Cognito<br> + Gửi yêu cầu đến API Gateway | 17/11/2026 | 17/11/2026 | [Serverless chat](https://000117.awsfcaj.com/) |
| 4 | - Lần theo cách tải lịch sử hội thoại<br> + Lambda nhận yêu cầu từ API Gateway<br> + Đọc dữ liệu hội thoại trong DynamoDB | 18/11/2026 | 18/11/2026 | [Serverless chat](https://000117.awsfcaj.com/) |
| 5 | - Đối chiếu CloudWatch Metrics và Logs<br> + Khoanh vùng thời điểm chỉ số thay đổi<br> + Tìm log của yêu cầu trong cùng khoảng thời gian | 19/11/2026 | 19/11/2026 | [CloudWatch & X-Ray](https://000085.awsfcaj.com/) |
| 6 | - Tìm hiểu cách đọc trace trên AWS X-Ray<br> + Thứ tự các dịch vụ xử lý yêu cầu<br> + Thời gian phản hồi của từng bước | 20/11/2026 | 20/11/2026 | [CloudWatch & X-Ray](https://000085.awsfcaj.com/) |

### Kết quả đạt được tuần 8

- Xác định được các thành phần trong bài **Serverless Chat**.
  - CloudFront phân phối giao diện từ bucket S3 riêng tư. Cognito quản lý người dùng và xác thực đăng nhập.
  - API Gateway tiếp nhận yêu cầu từ trình duyệt. Lambda xử lý yêu cầu và truy cập dữ liệu hội thoại trong DynamoDB.
- Phân biệt được ba nguồn thông tin khi kiểm tra một yêu cầu gặp lỗi.
  - **CloudWatch Metrics** cho biết thời điểm và mức độ biến động của chỉ số.
  - **CloudWatch Logs** lưu thông tin chi tiết của từng lần xử lý.
  - **AWS X-Ray** thể hiện các bước mà yêu cầu đã đi qua và thời gian của từng bước.
