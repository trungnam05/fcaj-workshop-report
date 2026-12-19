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

<table class="study-week">
<thead><tr><th scope="col">Thứ</th><th scope="col">Công việc</th><th scope="col">Từ ngày</th><th scope="col">Đến ngày</th><th scope="col">Nguồn tài liệu</th></tr></thead>
<tbody>
<tr><td rowspan="5">2–6</td><td>Phân tích luồng tải tệp từ trình duyệt qua CloudFront đến S3.</td><td rowspan="5">26/10/2026</td><td rowspan="5">30/10/2026</td><td><a href="https://000094.awsfcaj.com/vi/">CloudFront &amp; S3</a></td></tr>
<tr><td>Tìm hiểu cách áp dụng quy tắc lọc yêu cầu web.</td><td><a href="https://000026.awsfcaj.com/">AWS WAF</a></td></tr>
<tr><td>Tìm hiểu cách kiểm soát quyền truy cập bucket và đối tượng.</td><td><a href="https://000069.awsfcaj.com/">S3 Security</a></td></tr>
<tr><td>Tìm hiểu bảng, khóa chính và chỉ mục phụ trong DynamoDB.</td><td><a href="https://000060.awsfcaj.com/vi/">DynamoDB</a></td></tr>
<tr><td>So sánh cách đọc dữ liệu từ bộ nhớ đệm và từ nguồn dữ liệu gốc.</td><td><a href="https://000061.awsfcaj.com/vi/">ElastiCache</a></td></tr>
</tbody>
</table>

### Kết quả đạt được tuần 5

- Mô tả được quá trình tải một tệp tĩnh qua **Amazon CloudFront**.
  - Trình duyệt gửi yêu cầu đến CloudFront. Nếu bản lưu đệm còn hiệu lực, CloudFront trả tệp trực tiếp.
  - Khi chưa có bản lưu đệm, CloudFront lấy tệp từ S3 rồi trả về cho người dùng.
- Phân biệt được quy tắc lọc yêu cầu của **AWS WAF** với chính sách kiểm soát quyền truy cập dữ liệu của **Amazon S3**.
- Nắm được cách tổ chức và truy xuất dữ liệu trong **DynamoDB**.
  - Một bảng chứa các mục dữ liệu (item). Mỗi mục gồm các thuộc tính (attribute).
  - Khóa chính xác định duy nhất một mục. Chỉ mục phụ hỗ trợ truy vấn theo một khóa khác.
- Xác định được trường hợp dùng **ElastiCache** để giảm số lần đọc lặp lại và lưu ý cập nhật bộ nhớ đệm khi dữ liệu gốc thay đổi.
