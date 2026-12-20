---
title: "Worklog Tuần 11"
date: 2026-12-07
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11

- Nắm được cách dùng CloudWatch để theo dõi lỗi của hàm Lambda chuẩn hóa tin nhắn và nhận cảnh báo qua SNS.
- Tìm hiểu cách khắc phục lỗi SSH và kết nối ứng dụng Node.js trên EC2 với MySQL trên Amazon RDS.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Bắt đầu dự kiến | Hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Phân tích luồng tin nhắn đến của OmniInbox<br> + Webhook và Lambda Ingest<br> + Hàng đợi SQS và Lambda Normalizer<br>- Xác định Log Group cần kiểm tra khi xử lý lỗi | 07/12/2026 | 07/12/2026 | [AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html) |
| 3 | - Cấu hình CloudWatch Alarm cho Normalizer<br> + Metric Filter theo mẫu [NORMALIZER_FAILURE]<br> + Ngưỡng từ một lỗi trong 5 phút<br>- Chọn SNS Topic để nhận thông báo qua email | 08/12/2026 | 08/12/2026 | [CloudWatch](https://000008.awsfcaj.com/) |
| 4 | - Thực hành kết nối ứng dụng Node.js với Amazon RDS<br> + Đăng nhập EC2 bằng MobaXterm<br> + Xử lý lỗi thiếu libatomic.so.1<br> + Kiểm tra kết nối MySQL | 09/12/2026 | 09/12/2026 | [RDS](https://000005.awsfcaj.com/) |
| 5 | - Đối chiếu hai lỗi kết nối đến EC2<br> + Quyền đọc khóa riêng trên Windows<br> + Security Group chỉ mở cổng MySQL<br>- Phân biệt lỗi xác thực SSH và lỗi kết nối mạng | 10/12/2026 | 10/12/2026 | [Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/TroubleshootingInstancesConnecting.html) |
| 6 | - Tổng hợp các bước kiểm tra ứng dụng trên EC2<br> + Tiến trình Node.js lắng nghe trên cổng 5000<br> + Endpoint và tài khoản MySQL<br> + Thông báo kết nối RDS thành công | 11/12/2026 | 11/12/2026 | [Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ConnectToInstance.html) |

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
