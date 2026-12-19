---
title: "Worklog Tuần 4"
date: 2026-10-19
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4

- Tìm hiểu cách phân phối yêu cầu và điều chỉnh số máy EC2 theo tải.
- Đọc số liệu giám sát trên CloudWatch và tìm hiểu cách dùng Lambda để điều khiển lịch chạy EC2.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Tìm hiểu cách Elastic Load Balancing phân phối yêu cầu đến EC2. | 19/10/2026 | 19/10/2026 | [EC2 Auto Scaling](https://000006.awsfcaj.com/) |
| 3 | Phân tích cách Auto Scaling Group điều chỉnh số máy theo tải. | 20/10/2026 | 20/10/2026 | [EC2 Auto Scaling](https://000006.awsfcaj.com/) |
| 4 | Đọc biểu đồ CPUUtilization trên CloudWatch. | 21/10/2026 | 21/10/2026 | [CloudWatch](https://000008.awsfcaj.com/vi/) |
| 5 | Đối chiếu biểu đồ CPU với log ứng dụng trong cùng khoảng thời gian. | 22/10/2026 | 22/10/2026 | [CloudWatch](https://000008.awsfcaj.com/vi/) |
| 6 | Tìm hiểu cách tự động bật và tắt các máy chỉ dùng trong một số khung giờ. | 23/10/2026 | 23/10/2026 | [AWS Lambda](https://000022.awsfcaj.com/vi/) |

*Ngày học trong bảng là ước lượng theo tiến độ của tuần.*

### Kết quả đạt được tuần 4

- Phân biệt được hai chức năng trong kiến trúc mở rộng ứng dụng của bài **EC2 Auto Scaling**.
  - **Elastic Load Balancing** phân phối yêu cầu đến các máy đủ điều kiện nhận lưu lượng.
  - **Auto Scaling Group** điều chỉnh số máy theo chính sách mở rộng và giới hạn đã cấu hình.
- Xác định được cách tìm nguyên nhân khi biểu đồ **CloudWatch** ghi nhận CPU tăng cao.
  - Dùng chỉ số CPUUtilization để khoanh vùng thời điểm tải tăng.
  - Đọc log ứng dụng trong khoảng thời gian đó để tìm yêu cầu gặp lỗi.
- Giải thích được cách **Lambda** bật máy trước giờ sử dụng và dừng máy sau giờ làm việc trong ví dụ tối ưu chi phí EC2.
