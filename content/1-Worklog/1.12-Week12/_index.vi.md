---
title: "Worklog Tuần 12"
date: 2026-12-14
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12

- Cùng nhóm kiểm tra luồng tin nhắn và đối chiếu kết quả với nhật ký, email cảnh báo.
- Tổng hợp kết quả kiểm thử, đo thời gian nhận tin và hoàn thiện hướng dẫn thực hành.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Kiểm tra cảnh báo lỗi Normalizer<br>&emsp;+ Lịch sử cảnh báo trên CloudWatch<br>&emsp;+ Thông báo qua email<br>&emsp;+ Kết quả sau khi xử lý lại | 14/12/2026 | 14/12/2026 | [CloudWatch Alarms](https://000008.awsfcaj.com/vi/5-cloud-watch-alarm/) |
| 3 | - Rà soát nhật ký truy cập API Gateway<br>&emsp;+ Yêu cầu REST API<br>&emsp;+ Kết nối WebSocket | 15/12/2026 | 15/12/2026 | [REST API Logs](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-access-logging.html)<br>[WebSocket API Logs](https://docs.aws.amazon.com/apigateway/latest/developerguide/websocket-api-logging.html) |
| 4 | - Cùng nhóm kiểm tra hội thoại trên Portal<br>&emsp;+ Nội dung và thứ tự tin nhắn<br>&emsp;+ Lịch sử sau khi tải lại trang | 16/12/2026 | 16/12/2026 | [Kiểm tra ứng dụng chat](https://000117.awsfcaj.com/vi/6-identity/6.5-results/) |
| 5 | - Thiết lập cảnh báo cho DLQ<br>&emsp;+ Số tin đang chờ xử lý<br>&emsp;+ Điều kiện cảnh báo và thông báo qua SNS | 17/12/2026 | 17/12/2026 | [Cảnh báo DLQ](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/dead-letter-queues-alarms-cloudwatch.html) |
| 6 | - Tổng hợp kết quả kiểm thử và chuẩn bị tài liệu<br>&emsp;+ Thời gian nhận tin WebChat<br>&emsp;+ Ảnh minh chứng và nội dung demo<br>&emsp;+ Các bước dọn dẹp tài nguyên | 18/12/2026 | 18/12/2026 | [Quản lý tài nguyên AWS](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/checklistforunwantedcharges.html) |

### Kết quả đạt được tuần 12

- Đối chiếu được **hai email cảnh báo lỗi Normalizer** ngày 14/12 với lịch sử chuyển trạng thái trên CloudWatch.
- Tổng hợp kết quả **kiểm thử luồng tin nhắn** ngày 18/12
  - Nhóm đạt **17/17 bài kiểm thử** thuộc 11 kịch bản trên phiên bản được kiểm tra.
  - Em cùng các bạn kiểm tra nội dung, thứ tự hiển thị và lịch sử hội thoại khi tải lại trang.
- Phân biệt được hai mốc khi đo **thời gian gửi và nhận tin WebChat**
  - Phản hồi của API cho biết hệ thống đã tiếp nhận yêu cầu. Thời điểm tin xuất hiện trên Portal cho biết nhân viên đã có thể đọc tin.
  - Trong lượt đo riêng với **20 tin WebChat mô phỏng**, cả 20 tin đều xuất hiện trên Portal.
- Hoàn thiện phần **hướng dẫn thực hành** bằng tiếng Việt và tiếng Anh
  - Em sắp xếp ảnh minh chứng theo các bước thiết lập giám sát, kiểm tra cảnh báo và đối chiếu kết quả.
  - Em tổng hợp nội dung cho phần demo và lập danh sách tài nguyên cần kiểm tra trước khi dọn dẹp.
