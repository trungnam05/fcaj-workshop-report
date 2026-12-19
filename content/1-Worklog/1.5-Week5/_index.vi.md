---
title: "Worklog Tuần 5"
date: 2026-10-26
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5

- Tìm hiểu cách phân phối nội dung tĩnh từ Amazon S3 qua CloudFront.
- Phân biệt cách tổ chức dữ liệu trong DynamoDB với cách lưu dữ liệu tạm thời trong ElastiCache.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Phân tích luồng tải tệp từ trình duyệt qua CloudFront đến S3. | 26/10/2026 | 26/10/2026 | [CloudFront & S3](https://000094.awsfcaj.com/vi/) |
| 3 | Tìm hiểu cách áp dụng quy tắc lọc yêu cầu web. | 27/10/2026 | 27/10/2026 | [AWS WAF](https://000026.awsfcaj.com/) |
| 4 | Tìm hiểu cách kiểm soát quyền truy cập bucket và đối tượng. | 28/10/2026 | 28/10/2026 | [S3 Security](https://000069.awsfcaj.com/) |
| 5 | Tìm hiểu bảng, khóa chính và chỉ mục phụ trong DynamoDB. | 29/10/2026 | 29/10/2026 | [DynamoDB](https://000060.awsfcaj.com/vi/) |
| 6 | So sánh cách đọc dữ liệu từ bộ nhớ đệm và từ nguồn dữ liệu gốc. | 30/10/2026 | 30/10/2026 | [ElastiCache](https://000061.awsfcaj.com/vi/) |

*Ngày học trong bảng là ước lượng theo tiến độ của tuần.*

### Kết quả đạt được tuần 5

- Mô tả được quá trình tải một tệp tĩnh qua **Amazon CloudFront**.
  - Trình duyệt gửi yêu cầu đến CloudFront. Nếu bản lưu đệm còn hiệu lực, CloudFront trả tệp trực tiếp.
  - Khi chưa có bản lưu đệm, CloudFront lấy tệp từ S3 rồi trả về cho người dùng.
- Phân biệt được quy tắc lọc yêu cầu của **AWS WAF** với chính sách kiểm soát quyền truy cập dữ liệu của **Amazon S3**.
- Nắm được cách tổ chức và truy xuất dữ liệu trong **DynamoDB**.
  - Một bảng chứa các mục dữ liệu (item). Mỗi mục gồm các thuộc tính (attribute).
  - Khóa chính xác định duy nhất một mục. Chỉ mục phụ hỗ trợ truy vấn theo một khóa khác.
- Xác định được trường hợp dùng **ElastiCache** để giảm số lần đọc lặp lại và lưu ý cập nhật bộ nhớ đệm khi dữ liệu gốc thay đổi.
