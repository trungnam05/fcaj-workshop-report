---
title: "Worklog Tuần 12"
date: 2026-12-14
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12

- Đối chiếu kết quả kiểm thử luồng tin nhắn với log ứng dụng và email cảnh báo.
- Tổng hợp số liệu hiệu năng và hoàn thiện các phần phụ trách trong workshop của nhóm.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Rà soát Worklog hai ngôn ngữ trên Hugo và đối chiếu ảnh cấu hình CloudWatch, SNS với đề cương giám sát. | 14/12/2026 | 14/12/2026 | Hugo · FCJ |
| 2 | Nhóm kiểm thử hai lượt xử lý tin lỗi và ghi nhận kết quả chuyển tin vào hàng đợi lỗi (DLQ). | 14/12/2026 | 14/12/2026 | OmniInbox · 5.4.3 |
| 5 | Kiểm tra cấu hình cảnh báo khi có tin trong DLQ và lưu ảnh trạng thái ban đầu. | 17/12/2026 | 17/12/2026 | [SQS & SNS](https://000077.awsfcaj.com/) |
| 6 | Đối chiếu access log của REST và WebSocket. Hoàn thiện hướng dẫn giám sát bằng tiếng Việt và tiếng Anh. | 18/12/2026 | 18/12/2026 | OmniInbox · 5.3.7 |
| 6 | Tổng hợp kết quả kiểm thử luồng tin nhắn và tính lại các phân vị độ trễ từ dữ liệu WebChat mô phỏng. | 18/12/2026 | 18/12/2026 | R1810 · R1812 |
| 7 | Đối chiếu lịch sử hai cảnh báo với email. Rà lại hướng dẫn dọn tài nguyên và phần việc của từng thành viên. | 19/12/2026 | 19/12/2026 | OmniInbox · 5.4, 5.6 |
| 7 | Biên tập bài viết về cách gửi báo cáo định kỳ bằng EventBridge Scheduler và Lambda. | 19/12/2026 | 19/12/2026 | EventBridge Scheduler |

### Kết quả đạt được tuần 12

- Hoàn thiện hướng dẫn **giám sát OmniInbox** bằng tiếng Việt và tiếng Anh tại mục 5.3.7, gồm log Lambda, access log của REST và WebSocket, bộ lọc lỗi, cảnh báo CloudWatch và thông báo SNS.
- Đối chiếu kết quả **hai lượt kiểm thử lỗi ngày 14/12** với lịch sử CloudWatch và hộp thư nhận thông báo.
  - Mỗi tin lỗi được xử lý 5 lần trước khi chuyển vào hàng đợi lỗi (DLQ).
  - Hai email lúc **21:21 và 22:29** theo giờ Việt Nam khớp với cảnh báo lỗi của hàm chuẩn hóa tin nhắn.
  - Cảnh báo riêng của DLQ được tạo ngày 17/12. Đến 19/12, lịch sử chỉ ghi nhận trạng thái chuyển từ `INSUFFICIENT_DATA` sang `OK`. Chưa có bằng chứng cảnh báo này gửi email.
- Tổng hợp kết quả kiểm thử luồng tin nhắn của nhóm ngày 18/12. Lượt **R1812 đạt 17/17 bài Playwright** trên 11 kịch bản.
  - Nhóm kiểm thử với Telegram thật và ba kênh mô phỏng gồm WebChat, Shopee và Zalo.
  - Ở ca gửi lại tin WebChat, mã tin khớp giữa phản hồi API, sự kiện WebSocket và lịch sử hội thoại. Trạng thái chuyển từ `FAILED` sang `SENT`, giao diện chỉ hiển thị một tin.
- Kiểm tra lại số liệu của lượt đo hiệu năng **R1810** trên WebChat mô phỏng tại Sydney.
  - Portal nhận **20/20 tin nhắn**. Thời gian phản hồi webhook ở phân vị thứ 95 (p95) là **641,8 ms**.
  - Thời gian từ lúc gửi đến khi Portal nhận sự kiện WebSocket có p95 là **1.505 ms**. Phép đo kết thúc trước bước hiển thị tin trên trình duyệt.
- Hoàn thành bản nháp video demo và rà soát hướng dẫn dọn tài nguyên ở mục 5.6. Trong lần rà soát này, nhóm giữ nguyên tài nguyên và dữ liệu kiểm thử.
- Biên tập bài viết về cách gửi báo cáo định kỳ bằng **EventBridge Scheduler và AWS Lambda**.
