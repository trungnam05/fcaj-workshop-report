---
title: "Worklog Tuần 8"
date: 2026-11-16
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8

- Tìm hiểu kiến trúc của ứng dụng chat serverless trong First Cloud Journey.
- Phân biệt công cụ giám sát ứng dụng, phân tích chi phí và di chuyển cơ sở dữ liệu.

### Các công việc cần triển khai trong tuần này

<table class="study-week">
<thead><tr><th scope="col">Thứ</th><th scope="col">Công việc</th><th scope="col">Từ ngày</th><th scope="col">Đến ngày</th><th scope="col">Nguồn tài liệu</th></tr></thead>
<tbody>
<tr><td rowspan="5">2–6</td><td>Đọc sơ đồ từ lúc người dùng tải trang, đăng nhập đến khi truy cập hội thoại.</td><td rowspan="5">16/11/2026</td><td rowspan="5">20/11/2026</td><td><a href="https://000117.awsfcaj.com/">Serverless chat</a></td></tr>
<tr><td>Đối chiếu thông tin trong log, chỉ số theo thời gian và dấu vết của một yêu cầu.</td><td><a href="https://000085.awsfcaj.com/">CloudWatch &amp; X-Ray</a></td></tr>
<tr><td>Tìm hiểu quy trình phân tích báo cáo chi phí và mức sử dụng tài nguyên.</td><td><a href="https://000040.awsfcaj.com/vi/">Glue &amp; Athena</a></td></tr>
<tr><td>Tìm hiểu trường hợp di chuyển một máy ảo lên AWS.</td><td><a href="https://000014.awsfcaj.com/vi/">VM Import/Export</a></td></tr>
<tr><td>Phân biệt chuyển đổi lược đồ và di chuyển dữ liệu giữa hai hệ quản trị cơ sở dữ liệu.</td><td><a href="https://000043.awsfcaj.com/vi/">AWS SCT &amp; DMS</a></td></tr>
</tbody>
</table>

### Kết quả đạt được tuần 8

- Xác định được các thành phần trong bài **Serverless Chat**.
  - CloudFront phân phối giao diện từ bucket S3 riêng tư. Cognito quản lý người dùng và xác thực đăng nhập.
  - API Gateway tiếp nhận yêu cầu từ trình duyệt. Lambda xử lý yêu cầu và truy cập dữ liệu hội thoại trong DynamoDB.
- Phân biệt được ba nguồn thông tin khi kiểm tra một yêu cầu gặp lỗi.
  - **CloudWatch Metrics** cho biết thời điểm và mức độ biến động của chỉ số.
  - **CloudWatch Logs** lưu thông tin chi tiết của từng lần xử lý.
  - **AWS X-Ray** thể hiện các bước mà yêu cầu đã đi qua và thời gian của từng bước.
- Nắm được cách sử dụng **AWS Glue** để mô tả dữ liệu báo cáo và **Amazon Athena** để truy vấn chi phí theo dịch vụ.
- Phân biệt được việc chuyển máy ảo bằng VM Import/Export với chuyển cơ sở dữ liệu. Trong bài chuyển đổi cơ sở dữ liệu, SCT hỗ trợ chuyển lược đồ và DMS di chuyển bản ghi.
