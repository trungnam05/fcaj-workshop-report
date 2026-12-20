---
title: "Blog 4"
date: 2026-12-19
weight: 4
chapter: false
pre: " <b> 3.4. </b> "
---

## Chuyển tác vụ định kỳ từ crontab trên EC2 sang EventBridge Scheduler và AWS Lambda

**Người đăng** Dương Trung Nam · [Xem bài gốc trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/posts/2376039456494346/)

Giả sử một ứng dụng gửi báo cáo qua email vào **8 giờ sáng mỗi ngày**. Khi ứng dụng chỉ chạy trên một máy EC2, em có thể đặt lịch bằng crontab. Nếu Auto Scaling tăng số máy, mỗi máy có thể chạy riêng một bản sao của tác vụ này.

### Vì sao một báo cáo có thể được gửi ba lần?

Giả sử mỗi máy EC2 đều có cùng một dòng crontab và ứng dụng chưa có cơ chế chạy bù hay chống gửi trùng.

| Tình trạng lúc 8 giờ sáng | Kết quả |
| --- | --- |
| Một máy EC2 đang hoạt động | Báo cáo được gửi một lần. |
| Máy duy nhất khởi động lại và đến 8 giờ 05 phút mới hoạt động | Báo cáo sáng hôm đó bị bỏ lỡ. |
| Auto Scaling tăng số máy từ một lên ba trước 8 giờ | Mỗi máy gửi một email nên người nhận có ba bản giống nhau. |

### Tách lịch gửi báo cáo khỏi EC2

Em dùng Amazon EventBridge Scheduler để đặt một lịch chung với biểu thức `cron(0 8 * * ? *)` và múi giờ `Asia/Ho_Chi_Minh`. Đến giờ, Scheduler gọi hàm AWS Lambda để tổng hợp dữ liệu và gửi báo cáo qua email. Khi số máy EC2 tăng, số lịch gửi báo cáo vẫn giữ nguyên.

![Sơ đồ gửi báo cáo định kỳ bằng EventBridge Scheduler và AWS Lambda](/images/3-BlogsPosted/so-do-eventbridge-lambda.png)

### Vì sao vẫn cần chống gửi trùng?

Nếu dịch vụ email đã nhận yêu cầu nhưng Lambda hết thời gian chạy trước khi lưu trạng thái “đã gửi”, lần thử lại có thể tạo thêm một email.

Nếu dịch vụ email hỗ trợ khóa chống trùng, hàm Lambda có thể dùng cùng một khóa cho lần gửi đầu tiên và các lần thử lại. Nhờ đó, dịch vụ nhận ra yêu cầu đã xử lý và tránh gửi thêm một bản nữa.
