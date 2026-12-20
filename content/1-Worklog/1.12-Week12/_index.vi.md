---
title: "Worklog Tuần 12"
date: 2026-12-14
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12

- Nắm được cách kiểm tra luồng tin nhắn và đối chiếu kết quả với log ứng dụng, lịch sử cảnh báo CloudWatch và email SNS.
- Nắm được cách tổng hợp số liệu hiệu năng REST và WebSocket để trình bày kết quả kiểm thử OmniInbox trong workshop.

### Công việc trong tuần

| Thứ | Công việc | Bắt đầu dự kiến | Hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Đối chiếu hai lượt kiểm thử lỗi của nhóm<br> + Số lần xử lý lại trước khi tin vào DLQ<br> + Thời điểm Normalizer Alarm đổi trạng thái<br>- So khớp lịch sử CloudWatch với hai email SNS | 14/12/2026 | 14/12/2026 | [Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html) |
| 3 | - Đọc Access Log của REST API<br> + Phương thức và đường dẫn của yêu cầu<br> + Mã HTTP trả về<br> + Thời gian phản hồi và thời gian xử lý ở backend | 15/12/2026 | 15/12/2026 | [API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/set-up-logging.html) |
| 4 | - Đọc Access Log của WebSocket API<br> + Route và loại sự kiện<br> + Mã trạng thái khi gửi tin đến kết nối<br>- Đối chiếu yêu cầu POST đến @connections với log | 16/12/2026 | 16/12/2026 | [API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/websocket-api-logging.html) |
| 5 | - Cấu hình cảnh báo cho hàng đợi omni-inbound-dlq<br> + Chỉ số ApproximateNumberOfMessagesVisible<br> + Ngưỡng từ một tin trong một phút<br>- Kiểm tra trạng thái ban đầu của Alarm | 17/12/2026 | 17/12/2026 | [SQS & SNS](https://000077.awsfcaj.com/) |
| 6 | - Tổng hợp kết quả kiểm thử OmniInbox<br> + R1812 đạt 17/17 bài Playwright<br> + R1810 nhận đủ 20 tin WebChat<br>- Đối chiếu độ trễ REST và WebSocket theo từng tin | 18/12/2026 | 18/12/2026 | [R1810](../../../evidence/5-4-4-manual-2026-12-18-R1810-matched.csv) · [R1812](../../../evidence/5-4-1-manual-2026-12-18-R1812-final.csv) |
| 7 | - Kiểm thử DLQ Alarm với một tin WebChat gửi trực tiếp vào DLQ<br> + Theo dõi trạng thái ALARM trên CloudWatch<br> + Kiểm tra email cảnh báo từ Amazon SNS<br>- Chuyển tin về hàng đợi đầu vào bằng Redrive<br> + Kiểm tra tin nhắn trong DynamoDB và xác nhận Alarm trở về OK | 19/12/2026 | 19/12/2026 | [DLQ · UTC](../../../evidence/5-4-3-dlq-20261219.csv) |

### Kết quả đạt được tuần 12

- Hoàn thiện hướng dẫn **giám sát OmniInbox** bằng tiếng Việt và tiếng Anh tại mục 5.3.7, gồm log Lambda, access log của REST và WebSocket, bộ lọc lỗi, cảnh báo CloudWatch và thông báo SNS.
- Đối chiếu kết quả **hai lượt kiểm thử lỗi ngày 14/12** với lịch sử CloudWatch và hộp thư nhận thông báo.
  - Mỗi tin lỗi được xử lý 5 lần trước khi chuyển vào hàng đợi lỗi (DLQ).
  - Hai email lúc **21:21 và 22:29** theo giờ Việt Nam khớp với cảnh báo lỗi của hàm chuẩn hóa tin nhắn.
- Tổng hợp kết quả kiểm thử luồng tin nhắn của nhóm ngày 18/12. Lượt **R1812 đạt 17/17 bài Playwright** trên 11 kịch bản.
  - Nhóm kiểm thử với Telegram thật và ba kênh mô phỏng gồm WebChat, Shopee và Zalo.
  - Ở ca gửi lại tin WebChat, mã tin khớp giữa phản hồi API, sự kiện WebSocket và lịch sử hội thoại. Trạng thái chuyển từ `FAILED` sang `SENT`, giao diện chỉ hiển thị một tin.
- Kiểm tra lại số liệu của lượt đo hiệu năng **R1810** trên WebChat mô phỏng tại Sydney.
  - Portal nhận **20/20 tin nhắn**. Thời gian phản hồi webhook ở phân vị thứ 95 (p95) là **641,8 ms**.
  - Thời gian từ lúc gửi đến khi Portal nhận sự kiện WebSocket có p95 là **1.505 ms**. Phép đo kết thúc trước bước hiển thị tin trên trình duyệt.
- Hoàn thành bản nháp video demo và rà soát hướng dẫn dọn tài nguyên ở mục 5.6. Trong lần rà soát này, nhóm giữ nguyên tài nguyên và dữ liệu kiểm thử.
- Biên tập bài viết về cách gửi báo cáo định kỳ bằng **EventBridge Scheduler và AWS Lambda**.
- Ngày 19/12, tôi gửi một tin WebChat thử nghiệm trực tiếp vào DLQ. Cảnh báo chuyển sang `ALARM` lúc 19:41:06 và tôi nhận được email SNS. Sau khi chuyển tin về hàng đợi đầu vào, tôi kiểm tra DynamoDB và thấy đúng một tin. Alarm tự về `OK` lúc 19:47:06 (UTC+7).
