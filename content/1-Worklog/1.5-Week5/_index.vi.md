---
title: "Worklog Tuần 5"
date: 2026-10-26
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

**26/10 – 30/10 · Phân phối nội dung và lưu dữ liệu ứng dụng**

### Mục tiêu tuần 5

Dùng ví dụ trang bán hàng để phân biệt dữ liệu có thể lưu đệm với dữ liệu cần cập nhật theo từng giao dịch.

### Công việc trong tuần

*Ngày đọc và ôn tập được ước lượng theo tuần.*

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| T2 | Lần theo yêu cầu tải ảnh từ trình duyệt qua CloudFront về S3 khi bộ nhớ đệm chưa có ảnh. | 26/10/2026 | 26/10/2026 | [CloudFront](https://000094.awsfcaj.com/) |
| T3 | Xem cách lọc yêu cầu web và giới hạn quyền truy cập trực tiếp vào bucket. | 27/10/2026 | 27/10/2026 | [AWS WAF](https://000026.awsfcaj.com/) |
| T4 | So sánh cách tổ chức dữ liệu đơn hàng trong bảng quan hệ và trong DynamoDB. | 28/10/2026 | 28/10/2026 | [RDS](https://000005.awsfcaj.com/) |
| T5 | Xem ví dụ tìm một bản ghi theo khóa và đối chiếu với cách đọc nhiều bản ghi. | 29/10/2026 | 29/10/2026 | [DynamoDB](https://000060.awsfcaj.com/) |
| T6 | Đọc ví dụ lưu tạm dữ liệu thường được truy vấn và xem khi nào bản sao có thể cũ. | 30/10/2026 | 30/10/2026 | [ElastiCache](https://000061.awsfcaj.com/) |

### Kết quả đạt được tuần 5

Ảnh sản phẩm thường được nhiều người xem lại. CloudFront có thể trả ảnh đã lưu đệm gần người dùng, giảm số lượt lấy cùng một tệp từ S3.

Số lượng tồn kho thay đổi sau mỗi đơn hàng. Nếu hai người cùng đặt món hàng cuối cùng, ứng dụng phải kiểm tra số lượng ngay lúc ghi đơn. Con số hiển thị khi mở trang có thể đã cũ.

<details>
<summary><strong>Tài liệu Cloud Journey liên quan</strong></summary>

- **Dữ liệu và phân phối** · [DynamoDB](https://000060.awsfcaj.com/) · [ElastiCache](https://000061.awsfcaj.com/) · [AWS Networking](https://000092.awsfcaj.com/) · [CloudFront](https://000094.awsfcaj.com/) · [CloudFront](https://000130.awsfcaj.com/)
- **Khôi phục và kết nối** · [AWS Backup](https://000013.awsfcaj.com/) · [VPC Peering](https://000019.awsfcaj.com/) · [Transit Gateway](https://000020.awsfcaj.com/) · [SQS & SNS](https://000077.awsfcaj.com/)

</details>
