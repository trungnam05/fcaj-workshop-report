---
title: "Worklog Tuần 11"
date: 2026-12-07
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

**07/12 – 11/12 · Thiết lập cảnh báo OmniInbox và chạy ứng dụng Node.js với RDS**

### Mục tiêu tuần 11

Theo dõi bước chuẩn hóa tin nhắn của OmniInbox trên CloudWatch. Hoàn tất kết nối ứng dụng với MySQL trong bài lab cá nhân.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| T3 | Chạy giao diện với dữ liệu mô phỏng. Đọc sơ đồ từ webhook qua SQS đến hàm Lambda chuẩn hóa tin. | 08/12/2026 | 08/12/2026 | OmniInbox |
| T3 | Kiểm tra log group ở Sydney, tạo metric filter cho lỗi chuẩn hóa và cấu hình cảnh báo qua SNS. | 08/12/2026 | 08/12/2026 | [CloudWatch](https://000008.awsfcaj.com/) |
| T4 | Kiểm tra Security Group khi MobaXterm không kết nối được. Điều chỉnh quy tắc và đăng nhập lại qua SSH. | 09/12/2026 | 09/12/2026 | [EC2](https://000004.awsfcaj.com/) |
| T4 | Kiểm tra endpoint và tài khoản MySQL. Thoát khỏi dấu nhắc `mysql>` để chạy lệnh Linux rồi xử lý lỗi thiếu thư viện khi khởi động Node.js. | 09/12/2026 | 09/12/2026 | [RDS](https://000005.awsfcaj.com/) |
| T5–T6 | Rà lại trạng thái cảnh báo và cách đối chiếu log lỗi với thông báo qua email. | 10/12/2026 | 11/12/2026 | [CloudWatch & X-Ray](https://000085.awsfcaj.com/) |

### Kết quả đạt được tuần 11

**Giám sát OmniInbox.** Trên môi trường Sydney, em dùng mẫu `[NORMALIZER_FAILURE]` để đếm số lỗi trong log của Lambda. Em đặt ngưỡng cảnh báo cho metric `NormalizerFailures` từ một lỗi trong 5 phút và chọn SNS để gửi email.

Lúc em chụp màn hình, cảnh báo hiện `Insufficient data`. Em cần đối chiếu thêm lịch sử cảnh báo và email trong [tuần 12](../1.12-week12/). Giao diện chạy trên máy dùng dữ liệu giả lập nên em chưa dùng bản này để đo thời gian nhận tin.

**Bài thực hành EC2–RDS**

| Hiện tượng | Kết quả kiểm tra |
| --- | --- |
| EC2 đang chạy nhưng SSH không kết nối được | Security Group chỉ mở cổng MySQL. Sau khi sửa quy tắc, em đăng nhập được qua SSH. |
| Node.js báo thiếu `libatomic.so.1` | Sau khi xử lý lỗi thư viện, ứng dụng lắng nghe ở cổng `5000` và kết nối được với MySQL. |

Khi kiểm tra tài nguyên sau buổi lab, em gặp tùy chọn bảo vệ chống xóa trên RDS. Em chưa xác nhận được việc xóa cơ sở dữ liệu này.

<details>
<summary><strong>Tài liệu Cloud Journey liên quan</strong></summary>

- **Theo dõi lỗi** · [RDS](https://000005.awsfcaj.com/) · [SNS & SQS](https://000077.awsfcaj.com/) · [Serverless monitoring](https://000085.awsfcaj.com/) · [Quản lý tài liệu](https://000140.awsfcaj.com/)

</details>
