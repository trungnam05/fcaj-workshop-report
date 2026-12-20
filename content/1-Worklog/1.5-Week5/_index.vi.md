---
title: "Worklog Tuần 5"
date: 2026-10-26
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5

- Tìm hiểu cách phân phối nội dung từ S3 qua CloudFront và kiểm soát yêu cầu truy cập bằng AWS WAF.
- Phân biệt các dịch vụ cơ sở dữ liệu và làm quen với cách tổ chức, truy vấn dữ liệu trên DynamoDB.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu cách phân phối nội dung qua Amazon CloudFront<br>&emsp;+ Distribution và Origin<br>&emsp;+ Edge Location và bộ nhớ đệm<br>&emsp;+ Cache Behavior<br>- Tìm hiểu cách giới hạn quyền đọc S3 bằng Origin Access Control | 26/10/2026 | 26/10/2026 | [Amazon CloudFront](https://000094.awsfcaj.com/vi/)<br>[S3 Security](https://000069.awsfcaj.com/vi/) |
| 3 | - Tìm hiểu cách bảo vệ ứng dụng web bằng AWS WAF<br>&emsp;+ Web ACL và thứ tự xét quy tắc<br>&emsp;+ AWS Managed Rules<br>&emsp;+ IP Set và Rate-based Rule<br>- Xem cách kết hợp AWS WAF với CloudFront | 27/10/2026 | 27/10/2026 | [AWS WAF](https://000026.awsfcaj.com/vi/)<br>[Amazon CloudFront](https://000094.awsfcaj.com/vi/) |
| 4 | - So sánh các dịch vụ cơ sở dữ liệu<br>&emsp;+ Amazon RDS và Amazon Aurora<br>&emsp;+ Amazon DynamoDB<br>&emsp;+ Amazon ElastiCache<br>- Tìm hiểu cách kết nối ứng dụng trên EC2 với RDS | 28/10/2026 | 28/10/2026 | [Amazon RDS](https://000005.awsfcaj.com/vi/)<br>[Amazon DynamoDB](https://000060.awsfcaj.com/vi/) |
| 5 | - Tìm hiểu cách tổ chức dữ liệu trong DynamoDB<br>&emsp;+ Table, Item và Attribute<br>&emsp;+ Partition Key và Sort Key<br>&emsp;+ Global Secondary Index<br>- So sánh On-Demand và Provisioned Capacity | 29/10/2026 | 29/10/2026 | [Amazon DynamoDB](https://000060.awsfcaj.com/vi/) |
| 6 | - Tìm hiểu cách đọc và ghi dữ liệu bằng Lambda<br>&emsp;+ Thêm, đọc, sửa và xóa dữ liệu<br>&emsp;+ Query và Scan<br>&emsp;+ Ghi dữ liệu có điều kiện<br>&emsp;+ Time to Live (TTL) | 30/10/2026 | 30/10/2026 | [Amazon DynamoDB](https://000060.awsfcaj.com/vi/)<br>[AWS Lambda](https://000078.awsfcaj.com/vi/) |

### Kết quả đạt được tuần 5

- Hiểu cách **Amazon CloudFront** phân phối nội dung của một trang web
  - **Distribution** lưu cấu hình phân phối nội dung. **Origin** là nơi CloudFront lấy dữ liệu gốc, chẳng hạn một S3 Bucket.
  - Khi người dùng yêu cầu một hình ảnh, CloudFront kiểm tra bản sao tại **Edge Location**. Nếu chưa có bản sao hợp lệ, CloudFront tìm nội dung ở lớp tiếp theo hoặc lấy từ nguồn.
  - **Cache Behavior** cho phép áp dụng cách lưu đệm khác nhau theo đường dẫn. Tệp ảnh và yêu cầu API có thể dùng hai cấu hình riêng.
- Biết cách giới hạn quyền truy cập vào **Amazon S3** khi kết hợp với CloudFront
  - **Origin Access Control (OAC)** cho phép CloudFront ký yêu cầu gửi đến S3.
  - Khi cấu hình Bucket Policy phù hợp, người dùng có thể xem nội dung qua CloudFront trong khi bucket vẫn giữ chế độ riêng tư.
- Nắm được chức năng của các thành phần trong **AWS WAF**
  - **Web ACL** tập hợp các quy tắc dùng để kiểm tra yêu cầu gửi đến ứng dụng.
  - **AWS Managed Rules** cung cấp các nhóm quy tắc có sẵn để nhận diện những yêu cầu có dấu hiệu bất thường.
  - **IP Set** giúp áp dụng quy tắc cho những địa chỉ IP cụ thể.
  - **Rate-based Rule** giúp giới hạn các yêu cầu có tần suất cao trong một khoảng thời gian.
- Phân biệt được các dịch vụ lưu trữ và truy xuất dữ liệu
  - **RDS và Aurora** phù hợp với dữ liệu có quan hệ giữa nhiều bảng, chẳng hạn khách hàng, đơn hàng và sản phẩm.
  - **DynamoDB** lưu dữ liệu theo dạng khóa và giá trị hoặc tài liệu. Khi thiết kế bảng, em cần xác định trước ứng dụng thường tra cứu theo thông tin nào.
  - **ElastiCache** lưu những dữ liệu thường dùng trong bộ nhớ để giảm số lần truy vấn cơ sở dữ liệu chính.
- Biết những thông tin cần thiết để ứng dụng trên **EC2** kết nối đến **RDS**, gồm địa chỉ Endpoint, cổng kết nối, tài khoản cơ sở dữ liệu và quy tắc Security Group.
- Hiểu cách tổ chức dữ liệu trên **DynamoDB** qua ví dụ lưu lịch sử trò chuyện
  - Mỗi tin nhắn là một **Item**. Nội dung và người gửi là các **Attribute** của tin nhắn.
  - Có thể dùng mã cuộc trò chuyện làm **Partition Key** để nhóm các tin nhắn của cùng một cuộc trò chuyện.
  - **Sort Key** gồm thời gian và mã tin nhắn giúp sắp xếp các tin và phân biệt những tin gửi cùng thời điểm.
  - **Global Secondary Index** hỗ trợ tra cứu theo một khóa khác, chẳng hạn mã người gửi.
- Phân biệt được hai chế độ tính phí đọc và ghi của **DynamoDB**
  - **On-Demand** tính phí theo số yêu cầu đọc và ghi, phù hợp khi lưu lượng khó dự đoán.
  - **Provisioned** cho phép đặt trước mức đọc và ghi dự kiến của bảng.
- Biết cách lựa chọn thao tác khi đọc và ghi dữ liệu
  - **GetItem** đọc một bản ghi khi đã biết đầy đủ khóa chính. **Query** tìm các bản ghi có cùng giá trị khóa phân vùng.
  - **Scan** đọc lần lượt các mục trong bảng hoặc chỉ mục nên có thể tốn nhiều tài nguyên khi dữ liệu lớn.
  - **Conditional Write** cho phép kiểm tra điều kiện trước khi ghi, chẳng hạn chỉ thêm tin nhắn khi khóa đó chưa tồn tại.
  - **TTL** đánh dấu thời điểm dữ liệu hết hạn để DynamoDB tự động xóa sau đó.
