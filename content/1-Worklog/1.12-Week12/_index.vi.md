---
title: "Worklog Tuần 12"
date: 2026-12-14
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

**14/12 – 19/12 · Kiểm thử luồng tin nhắn, đo độ trễ và đối chiếu cảnh báo OmniInbox**

### Mục tiêu tuần 12

Kiểm tra tin nhắn đi đến đâu khi một bước xử lý gặp lỗi. Đối chiếu kết quả kiểm thử của nhóm với log, email và số liệu đo trên môi trường AWS Sydney.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| T2 | Rà soát Worklog hai ngôn ngữ trên Hugo và đối chiếu ảnh cấu hình CloudWatch, SNS với đề cương giám sát. | 14/12/2026 | 14/12/2026 | Hugo · FCJ |
| T2 | Ghi nhận hai lượt thử lỗi của nhóm để đối chiếu số lần xử lý, hàng đợi lỗi (DLQ) và thời điểm nhận email. | 14/12/2026 | 14/12/2026 | OmniInbox · 5.4.3 |
| T5 | Kiểm tra cấu hình cảnh báo khi có tin trong DLQ và lưu ảnh trạng thái ban đầu. | 17/12/2026 | 17/12/2026 | [SQS & SNS](https://000077.awsfcaj.com/) |
| T6 | Đối chiếu access log của REST và WebSocket. Hoàn thiện hướng dẫn giám sát bằng tiếng Việt và tiếng Anh. | 18/12/2026 | 18/12/2026 | OmniInbox · 5.3.7 |
| T6 | Tổng hợp kết quả kiểm thử luồng tin nhắn và tính lại các phân vị độ trễ từ dữ liệu WebChat mô phỏng. | 18/12/2026 | 18/12/2026 | R1810 · R1812 |
| T7 | Đối chiếu lịch sử hai cảnh báo với email. Rà lại hướng dẫn dọn tài nguyên và phần việc của từng thành viên. | 19/12/2026 | 19/12/2026 | OmniInbox · 5.4, 5.6 |
| T7 | Biên tập bài viết về cách gửi báo cáo định kỳ bằng EventBridge Scheduler và Lambda. | 19/12/2026 | 19/12/2026 | EventBridge Scheduler |

### Kết quả đạt được tuần 12

**Hai email cảnh báo đến từ đâu?** Trong hai lượt thử ngày 14/12, mỗi tin lỗi đều trải qua 5 lần xử lý rồi vào DLQ. Em đối chiếu lịch sử CloudWatch với hai email lúc 21:21 và 22:29 theo giờ Việt Nam. Cả hai khớp với cảnh báo của hàm chuẩn hóa tin.

Cảnh báo riêng cho DLQ được tạo ngày 17/12. Đến ngày 19/12, lịch sử chỉ ghi nhận lần chuyển từ `INSUFFICIENT_DATA` sang `OK`. Vì vậy, em chưa thể xác nhận cảnh báo này đã gửi email khi có tin trong hàng đợi.

**Kết quả kiểm thử của nhóm ngày 18/12**

| Lượt kiểm tra | Kết quả | Phạm vi |
| --- | --- | --- |
| R1812 | **17/17 bài Playwright đạt** | 11 kịch bản luồng tin nhắn. Nhóm dùng Telegram thật và mô phỏng WebChat, Shopee, Zalo. |
| R1810 | **20/20 tin đến Portal** | WebChat mô phỏng. p95 của webhook là 641,8 ms. p95 từ lúc gửi đến lúc Portal nhận sự kiện là 1.505 ms. |

Ở ca thử gửi lại một tin WebChat bị lỗi, em đối chiếu mã tin giữa phản hồi API, sự kiện WebSocket và lịch sử hội thoại. Tin chuyển từ `FAILED` sang `SENT` và chỉ xuất hiện một lần trên giao diện. Với phép đo R1810, mốc kết thúc là lúc Portal nhận sự kiện, trước khi trình duyệt vẽ tin nhắn.

Em đã tổng hợp phần giám sát, kiểm thử và bản nháp video demo. Ở mục 5.6, em viết và rà soát thứ tự dọn tài nguyên cùng danh sách người phụ trách. Các tài nguyên và dữ liệu kiểm thử vẫn được giữ nguyên trong lần rà soát này.

<details>
<summary><strong>Tài liệu Cloud Journey liên quan</strong></summary>

- **Đối chiếu trước khi nộp** · [CloudWatch](https://000008.awsfcaj.com/) · [CloudWatch & X-Ray](https://000085.awsfcaj.com/) · [SQS & SNS](https://000083.awsfcaj.com/)
- **Chương trình** · [Hướng học, dự án và câu hỏi thường gặp](https://cloudjourney.awsfcaj.com/8-fcjworkforce/)

</details>
