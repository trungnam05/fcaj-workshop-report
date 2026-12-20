---
title: "Worklog Tuần 4"
date: 2026-10-19
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4

- Tìm hiểu cách phân phối yêu cầu và điều chỉnh số lượng EC2 instance theo tải.
- Làm quen với các chỉ số trên CloudWatch và cách dùng Lambda để bật, tắt EC2 theo lịch.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Bắt đầu dự kiến | Hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu Elastic Load Balancing<br> + Listener và Target Group<br> + Health Check<br>- Theo dõi cách yêu cầu được chuyển đến máy EC2 | 19/10/2026 | 19/10/2026 | [EC2 Auto Scaling](https://000006.awsfcaj.com/) |
| 3 | - Tìm hiểu EC2 Auto Scaling<br> + Auto Scaling Group<br> + Số máy tối thiểu, mong muốn và tối đa<br> + Chính sách tăng và giảm số máy theo tải | 20/10/2026 | 20/10/2026 | [EC2 Auto Scaling](https://000006.awsfcaj.com/) |
| 4 | - Đọc biểu đồ Amazon CloudWatch<br> + Chỉ số CPUUtilization của EC2<br> + Khoảng thời gian và chu kỳ lấy mẫu<br>- Xác định thời điểm CPU tăng cao | 21/10/2026 | 21/10/2026 | [CloudWatch](https://000008.awsfcaj.com/vi/) |
| 5 | - Tìm hiểu CloudWatch Logs<br> + Log Group, Log Stream và Log Event<br>- Đối chiếu thời điểm CPU tăng với log ứng dụng | 22/10/2026 | 22/10/2026 | [CloudWatch](https://000008.awsfcaj.com/vi/) |
| 6 | - Tìm hiểu cách hẹn giờ chạy EC2<br> + Khung giờ sử dụng máy trong bài lab<br> + Vai trò của Lambda khi bật và dừng máy | 23/10/2026 | 23/10/2026 | [AWS Lambda](https://000022.awsfcaj.com/vi/) |

### Kết quả đạt được tuần 4

- Phân biệt được hai chức năng trong kiến trúc mở rộng ứng dụng của bài **EC2 Auto Scaling**.
  - **Elastic Load Balancing** phân phối yêu cầu đến các máy đủ điều kiện nhận lưu lượng.
  - **Auto Scaling Group** điều chỉnh số máy theo chính sách mở rộng và giới hạn đã cấu hình.
- Xác định được cách tìm nguyên nhân khi biểu đồ **CloudWatch** ghi nhận CPU tăng cao.
  - Dùng chỉ số CPUUtilization để khoanh vùng thời điểm tải tăng.
  - Đọc log ứng dụng trong khoảng thời gian đó để tìm yêu cầu gặp lỗi.
- Giải thích được cách **Lambda** bật máy trước giờ sử dụng và dừng máy sau giờ làm việc trong ví dụ tối ưu chi phí EC2.
