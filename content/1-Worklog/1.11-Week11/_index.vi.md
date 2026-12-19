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
| 3 | Chạy giao diện với dữ liệu mô phỏng. Đọc sơ đồ từ webhook qua SQS đến hàm Lambda chuẩn hóa tin. | 08/12/2026 | 08/12/2026 | OmniInbox |
| 3 | Kiểm tra log group ở Sydney, tạo metric filter cho lỗi chuẩn hóa và cấu hình cảnh báo qua SNS. | 08/12/2026 | 08/12/2026 | [CloudWatch](https://000008.awsfcaj.com/) |
| 4 | Kiểm tra Security Group khi MobaXterm không kết nối được. Điều chỉnh quy tắc và đăng nhập lại qua SSH. | 09/12/2026 | 09/12/2026 | [EC2](https://000004.awsfcaj.com/) |
| 4 | Kiểm tra endpoint và tài khoản MySQL. Thoát khỏi dấu nhắc `mysql>` để chạy lệnh Linux rồi xử lý lỗi thiếu thư viện khi khởi động Node.js. | 09/12/2026 | 09/12/2026 | [RDS](https://000005.awsfcaj.com/) |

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
