---
title: "Worklog Tuần 11"
date: 2026-12-07
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11

- Thiết lập cảnh báo để theo dõi quá trình xử lý tin nhắn của hệ thống.
- Chuẩn bị các bước kiểm tra khi tin nhắn bị trễ, bị lặp hoặc chưa hiển thị trên Portal.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Rà soát luồng xử lý tin nhắn cùng nhóm<br>&emsp;+ Các hàm Lambda cần theo dõi<br>&emsp;+ Nhật ký của từng hàm<br>&emsp;+ Thời gian lưu nhật ký | 07/12/2026 | 07/12/2026 | [CloudWatch Logs](https://000085.awsfcaj.com/vi/2-cloudwatch-monitor/2-1-cloudwatch-log/) |
| 3 | - Thiết lập phần giám sát trên CloudWatch và SNS<br>&emsp;+ Nhóm nhật ký của Lambda<br>&emsp;+ Chủ đề gửi cảnh báo<br>&emsp;+ Email nhận thông báo | 08/12/2026 | 08/12/2026 | [CloudWatch và SNS](https://000085.awsfcaj.com/vi/2-cloudwatch-monitor/2-3-cloudwatch-alarm/) |
| 4 | - Kiểm tra cách phát hiện lỗi của hàm Normalizer<br>&emsp;+ Dòng nhật ký báo lỗi<br>&emsp;+ Mẫu lọc và chỉ số đếm lỗi<br>&emsp;+ Điều kiện kích hoạt cảnh báo | 09/12/2026 | 09/12/2026 | [CloudWatch Metric Filter](https://000008.awsfcaj.com/vi/4-cloud-watch-logs/4.3-metric-filter/) |
| 5 | - Tìm hiểu cách theo dõi tin nhắn xử lý thất bại<br>&emsp;+ Cơ chế thử lại của SQS<br>&emsp;+ Điều kiện chuyển tin sang DLQ<br>&emsp;+ Chỉ số cần theo dõi trên hàng đợi | 10/12/2026 | 10/12/2026 | [Amazon SQS – DLQ](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html) |
| 6 | - Cùng nhóm chuẩn bị kịch bản kiểm thử<br>&emsp;+ Gửi và nhận tin nhắn<br>&emsp;+ Gửi lại cùng một tin<br>&emsp;+ Tải lại hội thoại sau khi mất kết nối | 11/12/2026 | 11/12/2026 | [Chat qua WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/websocket-api-chat-app.html) |

### Kết quả đạt được tuần 11

- Xác định được **nhóm nhật ký cần tra cứu** theo từng bước xử lý
  - Khi hệ thống chưa nhận được tin, em kiểm tra nhật ký của hàm tiếp nhận webhook.
  - Khi tin đã vào hàng đợi nhưng chưa xuất hiện trong lịch sử, em xem nhật ký của hàm **Normalizer**.
  - Khi nhân viên đã gửi phản hồi nhưng khách hàng chưa nhận được, em kiểm tra bước gửi tin ra ngoài.
- Thiết lập **Amazon SNS** để nhận thông báo qua email
  - Tạo chủ đề nhận thông báo từ CloudWatch và đăng ký địa chỉ email.
  - Biết cách kiểm tra trạng thái đăng ký trước khi thử cảnh báo.
- Thiết lập cảnh báo cho lỗi xử lý tin nhắn bằng **CloudWatch**
  - Hàm Normalizer có thể tự xử lý ngoại lệ và ghi lỗi vào nhật ký. Nếu chỉ xem chỉ số **Errors** của Lambda, em có thể bỏ sót trường hợp này.
  - Em dùng **Metric Filter** để đếm các dòng có chuỗi `[NORMALIZER_FAILURE]` và đặt cảnh báo theo số lỗi ghi nhận.
  - Khi chỉ số đạt ngưỡng đã đặt, CloudWatch chuyển trạng thái cảnh báo và gửi thông báo qua SNS.
- Phân biệt được hai tình huống cần **theo dõi riêng**
  - Lỗi ở một lần xử lý có thể được khắc phục trong lần thử tiếp theo.
  - Khi tin đã chuyển sang **DLQ**, nhóm cần kiểm tra nguyên nhân và quyết định cách xử lý lại. Chỉ số cần theo dõi là số tin đang chờ trong hàng đợi này.
- Thống nhất với nhóm những điểm cần đối chiếu khi **kiểm thử hội thoại**
  - Nội dung, kênh gửi và hội thoại hiển thị đúng với tin đã gửi.
  - Tin nhắn chỉ xuất hiện một lần khi gửi lại cùng một yêu cầu.
  - Sau khi tải lại trang, lịch sử vẫn hiển thị đầy đủ và đúng thứ tự.
