---
title: "Worklog Tuần 3"
date: 2026-10-12
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

**12/10 – 16/10 · Đường kết nối từ máy cá nhân đến EC2 và RDS**

### Mục tiêu tuần 3

Đọc sơ đồ VPC để biết cần kiểm tra ở đâu khi không kết nối được với máy chủ hoặc cơ sở dữ liệu.

### Công việc trong tuần

*Ngày đọc và ôn tập được ước lượng theo tuần.*

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| T2 | Xem vị trí của VPC, subnet và Availability Zone trên sơ đồ mạng. | 12/10/2026 | 12/10/2026 | [AWS Networking](https://000092.awsfcaj.com/) |
| T3 | Lần theo đường đi từ một public subnet qua route table đến Internet Gateway. | 13/10/2026 | 13/10/2026 | [VPC](https://000003.awsfcaj.com/) |
| T4 | Đọc quy tắc cho phép kết nối SSH vào EC2 và xem nguồn kết nối được phép. | 14/10/2026 | 14/10/2026 | [EC2](https://000004.awsfcaj.com/) |
| T5 | Xác định máy khởi tạo kết nối MySQL và nơi lấy endpoint của RDS. | 15/10/2026 | 15/10/2026 | [RDS](https://000005.awsfcaj.com/) |
| T6 | Đọc ví dụ phân giải tên miền và cách tra cứu thông tin tài nguyên bằng AWS CLI. | 16/10/2026 | 16/10/2026 | [Route 53](https://000010.awsfcaj.com/) |

### Kết quả đạt được tuần 3

Trong bài lab, máy cá nhân kết nối SSH đến EC2 qua cổng 22. Ứng dụng trên EC2 lại kết nối đến endpoint MySQL của RDS qua cổng 3306. Mỗi chặng có nguồn kết nối và quy tắc mạng riêng.

Cách đọc sơ đồ này giúp em xử lý [lỗi SSH ở tuần 11](../1.11-week11/). Lúc đó EC2 vẫn chạy nhưng nhóm bảo mật gắn với máy chỉ cho phép kết nối MySQL.

<details>
<summary><strong>Tài liệu Cloud Journey liên quan</strong></summary>

- **Máy chủ và giám sát** · [Lightsail](https://000045.awsfcaj.com/) · [Lightsail Containers](https://000046.awsfcaj.com/) · [EC2 Auto Scaling](https://000006.awsfcaj.com/) · [CloudWatch](https://000008.awsfcaj.com/) · [Route 53](https://000010.awsfcaj.com/) · [AWS CLI](https://000011.awsfcaj.com/)
- **Hệ thống doanh nghiệp** · [Windows](https://000093.awsfcaj.com/) · [Managed Microsoft AD](https://000095.awsfcaj.com/) · [AWS Service Screener](https://000101.awsfcaj.com/)

</details>
