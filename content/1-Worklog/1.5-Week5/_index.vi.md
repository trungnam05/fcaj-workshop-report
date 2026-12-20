---
title: "Worklog Tuần 5"
date: 2026-10-26
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5

- Tìm hiểu cách phân phối nội dung tĩnh từ Amazon S3 qua CloudFront.
- Nắm được cách chọn khóa phù hợp với nhu cầu truy vấn trong DynamoDB.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Bắt đầu dự kiến | Hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu Amazon CloudFront<br> + Content Delivery Network (CDN)<br> + Distribution và Origin<br> + Cache Behavior<br> + Origin Access Control (OAC)<br>- Tìm hiểu cách kết hợp CloudFront với Amazon S3 | 26/10/2026 | 26/10/2026 | [CloudFront & S3](https://000094.awsfcaj.com/vi/) |
| 3 | - Tìm hiểu AWS WAF<br> + Web ACL và Rule<br> + Điều kiện kiểm tra yêu cầu HTTP<br> + Hành động Allow, Block và Count | 27/10/2026 | 27/10/2026 | [AWS WAF](https://000026.awsfcaj.com/) |
| 4 | - Tìm hiểu cách bảo vệ nội dung trên S3<br> + Block Public Access<br> + Bucket Policy<br>- Phân biệt truy cập trực tiếp S3 và truy cập qua CloudFront | 28/10/2026 | 28/10/2026 | [S3 Security](https://000069.awsfcaj.com/) |
| 5 | - Tìm hiểu Amazon DynamoDB<br> + Table, Item và Attribute<br> + Partition Key và Sort Key | 29/10/2026 | 29/10/2026 | [DynamoDB](https://000060.awsfcaj.com/vi/) |
| 6 | - Tìm hiểu cách truy vấn DynamoDB<br> + Truy xuất một item bằng khóa chính<br> + Truy vấn theo khóa khác qua Secondary Index | 30/10/2026 | 30/10/2026 | [DynamoDB](https://000060.awsfcaj.com/vi/) |

### Kết quả đạt được tuần 5

- Mô tả được quá trình tải một tệp tĩnh qua **Amazon CloudFront**.
  - Trình duyệt gửi yêu cầu đến CloudFront. Nếu bản lưu đệm còn hiệu lực, CloudFront trả tệp trực tiếp.
  - Khi chưa có bản lưu đệm, CloudFront lấy tệp từ S3 rồi trả về cho người dùng.
- Phân biệt được quy tắc lọc yêu cầu của **AWS WAF** với chính sách kiểm soát quyền truy cập dữ liệu của **Amazon S3**.
- Nắm được cách tổ chức và truy xuất dữ liệu trong **DynamoDB**.
  - Một bảng chứa các mục dữ liệu (item). Mỗi mục gồm các thuộc tính (attribute).
  - Khóa chính xác định duy nhất một mục. Chỉ mục phụ hỗ trợ truy vấn theo một khóa khác.
