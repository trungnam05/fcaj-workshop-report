---
title: "Worklog Tuần 4"
date: 2026-10-19
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

**19/10 – 23/10 · Mở rộng ứng dụng và xử lý tác vụ bằng Lambda**

### Mục tiêu tuần 4

Tìm hiểu cách phục vụ nhiều lượt truy cập và chọn nơi chạy một tác vụ chỉ diễn ra theo lịch.

### Công việc trong tuần

*Ngày đọc và ôn tập được ước lượng theo tuần.*

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| T2 | Xem ví dụ EC2 Auto Scaling điều chỉnh số máy khi tải thay đổi. | 19/10/2026 | 19/10/2026 | [Auto Scaling](https://000006.awsfcaj.com/) |
| T3 | Đọc biểu đồ CPU và đối chiếu khoảng thời gian tải tăng với log của ứng dụng. | 20/10/2026 | 20/10/2026 | [CloudWatch](https://000008.awsfcaj.com/) |
| T4 | Đọc ví dụ dùng Lambda để bật, tắt EC2 theo lịch. | 21/10/2026 | 21/10/2026 | [Lambda](https://000022.awsfcaj.com/) |
| T5 | Tìm hiểu cách lưu tệp tĩnh trong bucket và cách ứng dụng truy cập từng đối tượng. | 22/10/2026 | 22/10/2026 | [S3](https://000057.awsfcaj.com/) |
| T6 | Theo dõi cách hàm Lambda trong ví dụ Book Store làm việc với S3 và DynamoDB. | 23/10/2026 | 23/10/2026 | [Book Store](https://000078.awsfcaj.com/) |

### Kết quả đạt được tuần 4

Với một website đang có nhiều người truy cập, em cần xem tải thay đổi ra sao trước khi cân nhắc tăng số máy. Biểu đồ CPU cho biết nên xem log vào khoảng nào. Muốn tìm yêu cầu bị lỗi, em phải đọc chi tiết từng lần xử lý.

Ví dụ bật, tắt EC2 giúp em hình dung một công việc có thời điểm bắt đầu và kết thúc rõ ràng. Đến [tuần 12](../1.12-week12/), em dùng một tình huống tương tự khi viết về việc gửi báo cáo định kỳ.

<details>
<summary><strong>Tài liệu Cloud Journey liên quan</strong></summary>

- **Vận hành** · [Lambda](https://000022.awsfcaj.com/) · [Grafana](https://000029.awsfcaj.com/) · [Kiro](https://000036.awsfcaj.com/) · [Resource Groups](https://000027.awsfcaj.com/) · [IAM tags](https://000028.awsfcaj.com/) · [Systems Manager](https://000031.awsfcaj.com/) · [Session Manager](https://000058.awsfcaj.com/)
- **Sử dụng tài nguyên** · [EC2 sizing](https://000032.awsfcaj.com/) · [VPC Flow Logs](https://000074.awsfcaj.com/) · [Billing IAM](https://000075.awsfcaj.com/) · [Service Quotas](https://000063.awsfcaj.com/) · [Cost & Usage](https://000064.awsfcaj.com/) · [EBS snapshots](https://000088.awsfcaj.com/) · [AWS Backup](https://000089.awsfcaj.com/)

</details>
