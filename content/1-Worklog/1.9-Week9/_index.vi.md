---
title: "Worklog Tuần 9"
date: 2026-11-23
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9

- Tìm hiểu cách lưu trữ, truy vấn và trực quan hóa dữ liệu trên AWS.
- Phân biệt bài toán thống kê dữ liệu với bài toán phân loại bằng học máy.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Tìm hiểu cách lưu dữ liệu gốc và dữ liệu đã xử lý trên S3. | 23/11/2026 | 23/11/2026 | [Data Lake on AWS](https://000035.awsfcaj.com/vi/) |
| 3 | Tìm hiểu cách sử dụng SQL để truy vấn dữ liệu trên S3. | 24/11/2026 | 24/11/2026 | [Amazon Athena](https://000106.awsfcaj.com/vi/) |
| 4 | Xem quy trình tạo biểu đồ và bảng điều khiển từ tập dữ liệu mẫu. | 25/11/2026 | 25/11/2026 | [Amazon QuickSight](https://000073.awsfcaj.com/vi/) |
| 5 | Đọc phần giới thiệu Amazon SageMaker trong lộ trình học máy. | 26/11/2026 | 26/11/2026 | [AI/ML on AWS](https://cloudjourney.awsfcaj.com/7-aimlservice/) |
| 6 | Tìm hiểu hướng học liên quan đến vận hành và kiểm thử ứng dụng. | 27/11/2026 | 27/11/2026 | [FCJ Workforce](https://cloudjourney.awsfcaj.com/8-fcjworkforce/) |

*Ngày học trong bảng là ước lượng theo tiến độ của tuần.*

### Kết quả đạt được tuần 9

- Xác định được vai trò của các dịch vụ trong quy trình phân tích dữ liệu.
  - **Amazon S3** lưu dữ liệu gốc và dữ liệu đã xử lý trong data lake.
  - **Amazon Athena** hỗ trợ truy vấn dữ liệu trên S3 bằng SQL.
  - **Amazon QuickSight** sử dụng tập dữ liệu để tạo biểu đồ và dashboard.
- Phân biệt được hai bài toán khi liên hệ với dữ liệu tin nhắn.
  - Thống kê số tin theo ngày cần thời điểm nhận và mã tin để tránh đếm trùng.
  - Phân loại tin khiếu nại bằng học có giám sát cần dữ liệu đã gắn nhãn và tập dữ liệu để đánh giá kết quả.
- **Tiến độ của nhóm** – Nhóm bắt đầu xác định phạm vi và kiến trúc của **OmniInbox**, hệ thống quản lý hội thoại đa kênh. Phần công việc cá nhân bắt đầu vào [tuần 10](../1.10-week10/).
