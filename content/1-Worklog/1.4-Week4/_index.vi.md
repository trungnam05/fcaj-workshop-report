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

<table class="study-week">
<thead><tr><th scope="col">Thứ</th><th scope="col">Công việc</th><th scope="col">Từ ngày</th><th scope="col">Đến ngày</th><th scope="col">Nguồn tài liệu</th></tr></thead>
<tbody>
<tr><td rowspan="3">2–6</td><td>Đọc kiến trúc ứng dụng sử dụng Elastic Load Balancing và Auto Scaling Group.</td><td rowspan="3">19/10/2026</td><td rowspan="3">23/10/2026</td><td><a href="https://000006.awsfcaj.com/">EC2 Auto Scaling</a></td></tr>
<tr><td>Đối chiếu biểu đồ CPU với log ứng dụng trong cùng khoảng thời gian.</td><td><a href="https://000008.awsfcaj.com/vi/">CloudWatch</a></td></tr>
<tr><td>Tìm hiểu cách tự động bật và tắt các máy chỉ dùng trong một số khung giờ.</td><td><a href="https://000022.awsfcaj.com/vi/">AWS Lambda</a></td></tr>
</tbody>
</table>

### Kết quả đạt được tuần 4

- Phân biệt được hai chức năng trong kiến trúc mở rộng ứng dụng của bài **EC2 Auto Scaling**.
  - **Elastic Load Balancing** phân phối yêu cầu đến các máy đủ điều kiện nhận lưu lượng.
  - **Auto Scaling Group** điều chỉnh số máy theo chính sách mở rộng và giới hạn đã cấu hình.
- Xác định được cách tìm nguyên nhân khi biểu đồ **CloudWatch** ghi nhận CPU tăng cao.
  - Dùng chỉ số CPUUtilization để khoanh vùng thời điểm tải tăng.
  - Đọc log ứng dụng trong khoảng thời gian đó để tìm yêu cầu gặp lỗi.
- Giải thích được cách **Lambda** bật máy trước giờ sử dụng và dừng máy sau giờ làm việc trong ví dụ tối ưu chi phí EC2.
