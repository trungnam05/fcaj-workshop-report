---
title: "Worklog Tuần 9"
date: 2026-11-23
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9

- Làm quen với cách lưu dữ liệu trên S3, truy vấn bằng Athena và tạo biểu đồ bằng QuickSight.
- Nắm được cách đếm tin nhắn theo messageId để tránh đếm trùng khi một sự kiện được gửi lại.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Bắt đầu dự kiến | Hoàn thành dự kiến | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu cách tổ chức dữ liệu trên S3<br> + Dữ liệu gốc và dữ liệu đã xử lý<br> + Cách chia dữ liệu theo mục đích truy vấn | 23/11/2026 | 23/11/2026 | [Data Lake on AWS](https://000035.awsfcaj.com/vi/) |
| 3 | - Tìm hiểu Amazon Athena<br> + Nguồn dữ liệu trên S3<br> + Câu lệnh SQL để lọc và tổng hợp bản ghi | 24/11/2026 | 24/11/2026 | [Amazon Athena](https://000106.awsfcaj.com/vi/) |
| 4 | - Đọc ví dụ phân tích chi phí AWS<br> + AWS Glue Data Catalog<br> + Truy vấn chi phí theo dịch vụ bằng Athena | 25/11/2026 | 25/11/2026 | [Glue & Athena](https://000040.awsfcaj.com/vi/) |
| 5 | - Tìm hiểu Amazon QuickSight<br> + Dataset và biểu đồ<br> + Cách đưa biểu đồ lên dashboard | 26/11/2026 | 26/11/2026 | [Amazon QuickSight](https://000073.awsfcaj.com/vi/) |
| 6 | - Liên hệ bài toán thống kê với dữ liệu tin nhắn<br> + Nhóm tin theo ngày nhận<br> + Dùng mã tin để tránh đếm trùng | 27/11/2026 | 27/11/2026 | [Amazon Athena](https://000106.awsfcaj.com/vi/) |

### Kết quả đạt được tuần 9

- Xác định được vai trò của các dịch vụ trong quy trình phân tích dữ liệu.
  - **Amazon S3** lưu dữ liệu gốc và dữ liệu đã xử lý trong data lake.
  - **Amazon Athena** hỗ trợ truy vấn dữ liệu trên S3 bằng SQL.
  - **Amazon QuickSight** sử dụng tập dữ liệu để tạo biểu đồ và dashboard.
- Khi thống kê tin nhắn trong một hội thoại, có thể đếm các messageId khác nhau để tránh tính lại tin đã gửi trước đó.
