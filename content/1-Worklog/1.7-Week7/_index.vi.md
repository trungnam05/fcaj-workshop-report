---
title: "Worklog Tuần 7"
date: 2026-11-09
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

**09/11 – 13/11 · Xử lý sự kiện với Lambda, SQS và SNS**

### Mục tiêu tuần 7

Theo dõi một đơn hàng qua nhiều bước để phân biệt lúc hệ thống nhận yêu cầu và lúc người dùng nhận thông báo.

### Công việc trong tuần

*Ngày đọc và ôn tập được ước lượng theo tuần.*

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| T2 | Đọc cách tách một chức năng khỏi ứng dụng nguyên khối và xem phần dữ liệu nào cần thay đổi. | 09/11/2026 | 09/11/2026 | [DevAx](https://000050.awsfcaj.com/) |
| T3 | So sánh ý tưởng thuê máy GPU theo giờ với một ứng dụng web nhỏ, tính đến thời gian máy chờ giữa các buổi demo. | 10/11/2026 | 10/11/2026 | [AWS Free Tier](https://000001.awsfcaj.com/) |
| T4 | Lần theo yêu cầu từ giao diện Book Store qua API Gateway đến Lambda. | 11/11/2026 | 11/11/2026 | [API Gateway](https://000079.awsfcaj.com/) |
| T5 | Đọc cách xử lý đơn hàng qua hàng đợi và gửi thông báo cho bên nhận. | 12/11/2026 | 12/11/2026 | [SQS & SNS](https://000083.awsfcaj.com/) |
| T6 | Xem cách tra cứu log của từng bước khi người dùng chưa nhận được thông báo. | 13/11/2026 | 13/11/2026 | [CloudWatch & X-Ray](https://000085.awsfcaj.com/) |

### Kết quả đạt được tuần 7

Một đơn hàng đã được tiếp nhận vẫn có thể đang chờ xử lý. Em dùng hai câu hỏi để đọc sơ đồ của bài Book Store.

| Câu hỏi | Thành phần cần xem |
| --- | --- |
| Công việc đang chờ ở đâu? | Hàng đợi SQS và tiến trình đọc tin |
| Ai sẽ nhận thông báo? | SNS topic và các đăng ký nhận tin |

Khi cân nhắc đề tài cuối kỳ, em ưu tiên ứng dụng web có thể minh họa cả trường hợp xử lý thành công và trường hợp một bước gặp lỗi.

<details>
<summary><strong>Tài liệu Cloud Journey liên quan</strong></summary>

- **DevAx** · [Monolith](https://000050.awsfcaj.com/) · [CI/CD](https://000051.awsfcaj.com/) · [Microservices](https://000052.awsfcaj.com/) · [Data workflows](https://000053.awsfcaj.com/) · [Events](https://000054.awsfcaj.com/) · [SPA authentication](https://000055.awsfcaj.com/) · [AI integration](https://000056.awsfcaj.com/)
- **Book Store** · [Lambda](https://000078.awsfcaj.com/) · [Frontend](https://000079.awsfcaj.com/) · [SAM](https://000080.awsfcaj.com/) · [Cognito](https://000081.awsfcaj.com/) · [DNS & SSL](https://000082.awsfcaj.com/) · [SQS & SNS](https://000083.awsfcaj.com/) · [CI/CD](https://000084.awsfcaj.com/) · [Monitoring](https://000085.awsfcaj.com/) · [AppSync](https://000086.awsfcaj.com/)

</details>
