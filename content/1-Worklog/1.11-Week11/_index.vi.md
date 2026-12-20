---
title: "Worklog Tuần 11"
date: 2026-12-07
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11

- Theo dõi lỗi của hàm Lambda chuẩn hóa tin nhắn bằng CloudWatch và SNS.
- Khắc phục lỗi SSH và chạy ứng dụng Node.js trên EC2 với cơ sở dữ liệu MySQL.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Lần theo đường đi của tin nhắn từ webhook qua SQS đến Lambda để xác định nơi cần xem log khi xử lý thất bại. | 07/12/2026 | 07/12/2026 | [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html) |
| 3 | Thiết lập cảnh báo CloudWatch qua SNS cho lỗi chuẩn hóa tin nhắn của OmniInbox. | 08/12/2026 | 08/12/2026 | [CloudWatch](https://000008.awsfcaj.com/) |
| 4 | Khắc phục lỗi kết nối để chạy ứng dụng Node.js trên EC2 với MySQL trên RDS. | 09/12/2026 | 09/12/2026 | [RDS](https://000005.awsfcaj.com/) |
| 5 | Đối chiếu lỗi SSH do quyền đọc tệp khóa với lỗi kết nối do Security Group chỉ mở cổng MySQL. | 10/12/2026 | 10/12/2026 | [Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/TroubleshootingInstancesConnecting.html) |
| 6 | Tổng hợp các bước kiểm tra khi ứng dụng Node.js trên EC2 khởi động nhưng cần xác nhận kết nối MySQL. | 11/12/2026 | 11/12/2026 | [Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ConnectToInstance.html) |

*Ngày bổ sung được ước lượng theo ghi chú trong tuần (thứ 2, thứ 5, thứ 6).*

### Kết quả đạt được tuần 11

- Xác định được đường đi của tin nhắn đến trong **OmniInbox** từ webhook qua SQS đến hàm Lambda chuẩn hóa dữ liệu.
- Thiết lập cảnh báo trên **Amazon CloudWatch** tại Region Sydney (`ap-southeast-2`).
  - Tạo metric filter theo mẫu `[NORMALIZER_FAILURE]` trong log của hàm chuẩn hóa.
  - Đặt ngưỡng cho chỉ số `NormalizerFailures` ở mức **từ một lỗi trong 5 phút** và chọn Amazon SNS làm kênh thông báo.
  - Lúc ghi nhận cấu hình, cảnh báo hiển thị `Insufficient data`. Kết quả đối chiếu email được ghi tại [tuần 12](../1.12-week12/).
- Hoàn thành phần kết nối ứng dụng trong bài thực hành **Amazon EC2 và Amazon RDS**.
  - Phát hiện Security Group gắn với EC2 chỉ mở cổng MySQL. Sau khi điều chỉnh quy tắc, đã đăng nhập được qua SSH bằng MobaXterm.
  - Kiểm tra endpoint, tài khoản MySQL và xử lý lỗi thiếu thư viện `libatomic.so.1` khi khởi động Node.js.
  - Ứng dụng **lắng nghe trên cổng 5000** và **kết nối thành công với MySQL trên RDS**.
