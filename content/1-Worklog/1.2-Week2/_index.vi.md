---
title: "Worklog Tuần 2"
date: 2026-10-05
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

**05/10 – 09/10 · Quyền truy cập và cách chuẩn bị một máy EC2**

### Mục tiêu tuần 2

Phân biệt quyền của người dùng AWS, cách đăng nhập máy Linux và quyền mà ứng dụng cần khi chạy trên EC2.

### Công việc trong tuần

*Ngày đọc và ôn tập được ước lượng theo tuần.*

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| T2 | Đối chiếu ngưỡng cảnh báo trong bài Budgets với các khoản phí cần theo dõi khi chạy máy ảo. | 05/10/2026 | 05/10/2026 | [AWS Budgets](https://000007.awsfcaj.com/) |
| T3 | Đọc một IAM policy mẫu, tìm thao tác được phép và tài nguyên mà quyền đó áp dụng. | 06/10/2026 | 06/10/2026 | [IAM](https://000002.awsfcaj.com/) |
| T4 | Tìm hiểu cách chọn AMI và loại máy cho ứng dụng Linux. | 07/10/2026 | 07/10/2026 | [EC2](https://000004.awsfcaj.com/) |
| T5 | So sánh việc dùng key pair để SSH với việc gắn IAM role cho ứng dụng đọc tệp trên S3. | 08/10/2026 | 08/10/2026 | [IAM role](https://000048.awsfcaj.com/) |
| T6 | Đối chiếu website tĩnh trên S3 với ứng dụng chạy trên EC2 và lưu dữ liệu trong RDS. | 09/10/2026 | 09/10/2026 | [RDS](https://000005.awsfcaj.com/) |

### Kết quả đạt được tuần 2

Ban đầu em dễ nhầm giữa quyền đăng nhập vào máy và quyền truy cập dữ liệu của ứng dụng. Ví dụ đọc tệp từ S3 giúp em tách hai việc này.

| Việc cần làm | Thông tin cần kiểm tra |
| --- | --- |
| Thao tác trên AWS Console | Danh tính đang đăng nhập và quyền IAM |
| Đăng nhập Linux qua SSH | Tên người dùng và khóa riêng khớp với khóa công khai trên máy |
| Đọc tệp từ ứng dụng trên EC2 | Quyền đọc đối tượng S3 của role gắn với EC2 |

<details>
<summary><strong>Tài liệu Cloud Journey liên quan</strong></summary>

- **Quyền và mạng** · [IAM](https://000002.awsfcaj.com/) · [VPC](https://000003.awsfcaj.com/) · [EC2](https://000004.awsfcaj.com/) · [EC2 & IAM role](https://000048.awsfcaj.com/)
- **Môi trường và lưu trữ** · [Cloud9](https://000049.awsfcaj.com/) · [S3](https://000057.awsfcaj.com/) · [RDS](https://000005.awsfcaj.com/)

</details>
