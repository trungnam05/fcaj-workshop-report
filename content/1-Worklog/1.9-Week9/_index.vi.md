---
title: "Worklog Tuần 9"
date: 2026-11-23
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9

- Cùng nhóm xác định nhu cầu của người dùng, chức năng chính và phạm vi thực hiện dự án.
- Tìm hiểu kiến trúc hệ thống và xác định những bước cần theo dõi khi kiểm tra luồng tin nhắn.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Trao đổi với nhóm về đề tài OmniInbox<br>&emsp;+ Khó khăn khi quản lý tin nhắn trên nhiều kênh<br>&emsp;+ Các chức năng của hộp thư chung<br>- Thống nhất phạm vi và phân công công việc | 23/11/2026 | 23/11/2026 | [AWS Serverless Architecture](https://aws.amazon.com/architecture/serverless/) |
| 3 | - Phân tích cách nhân viên sử dụng hệ thống<br>&emsp;+ Đăng nhập và xem danh sách hội thoại<br>&emsp;+ Tiếp nhận và trả lời tin nhắn<br>&emsp;+ Xem lại lịch sử trao đổi<br>- Tìm hiểu các dịch vụ AWS phù hợp | 24/11/2026 | 24/11/2026 | [AWS Architecture Center](https://aws.amazon.com/architecture/) |
| 4 | - Cùng nhóm rà soát sơ đồ kiến trúc<br>&emsp;+ Luồng nhận tin từ các kênh<br>&emsp;+ Xử lý và lưu trữ tin nhắn<br>&emsp;+ Cập nhật hội thoại trên Portal<br>- Xác định các bước cần ghi nhật ký | 25/11/2026 | 25/11/2026 | [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) |
| 5 | - Tìm hiểu dự toán chi phí của nhóm<br>&emsp;+ Số lượng người dùng và tin nhắn dự kiến<br>&emsp;+ Lưu lượng API và dung lượng nhật ký<br>&emsp;+ Ngân sách vận hành theo tháng | 26/11/2026 | 26/11/2026 | [AWS Pricing Calculator](https://calculator.aws/) |
| 6 | - Trao đổi về những tình huống cần kiểm tra<br>&emsp;+ Tin nhắn bị gửi lặp<br>&emsp;+ Xử lý tin nhắn thất bại<br>&emsp;+ Mất kết nối khi đang mở hội thoại<br>- Đề xuất cách theo dõi từng trường hợp | 27/11/2026 | 27/11/2026 | [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/) |

### Kết quả đạt được tuần 9

- Cùng nhóm thống nhất đề tài **OmniInbox – Hệ thống chăm sóc khách hàng đa kênh trên nền tảng AWS**
  - Nhân viên có thể tiếp nhận và trả lời tin nhắn trên một giao diện chung, hạn chế bỏ sót hội thoại khi chuyển qua lại giữa nhiều kênh.
  - Nhóm chọn **Telegram** làm kênh kết nối thực tế. **Shopee, Zalo và WebChat** được mô phỏng để kiểm tra cách hệ thống tiếp nhận tin từ nhiều nguồn.
- Xác định được **phần việc của em** trong dự án
  - Theo dõi quá trình xử lý tin nhắn và thiết lập cảnh báo khi có lỗi.
  - Phối hợp với các bạn kiểm tra việc gửi, nhận tin và tổng hợp kết quả kiểm thử.
  - Chuẩn bị nội dung minh họa cho phần demo và viết hướng dẫn thực hành bằng tiếng Việt và tiếng Anh.
- Hiểu lý do nhóm lựa chọn **kiến trúc serverless** kết hợp với hàng đợi
  - Các hàm Lambda đảm nhận từng công việc như nhận tin, chuẩn hóa dữ liệu và gửi phản hồi.
  - SQS lưu tạm tin nhắn để bộ phận tiếp nhận có thể tiếp tục nhận yêu cầu trong lúc các tin trước đang được xử lý.
  - Khi một tin gặp lỗi, nhóm có thể kiểm tra lại bước xử lý liên quan dựa trên nhật ký và trạng thái hàng đợi.
- Nắm được **đường đi của tin nhắn** trên sơ đồ kiến trúc
  - Yêu cầu từ kênh gửi đến API Gateway và được hàm Lambda tiếp nhận trước khi đưa vào SQS.
  - Hàm **Normalizer** chuyển dữ liệu từ các kênh về cùng định dạng để lưu vào DynamoDB.
  - Khi nhân viên đang trực tuyến, hệ thống có thể cập nhật tin mới trên **Portal** qua WebSocket.
  - Khi mở lại hội thoại, nhân viên có thể xem các tin đã lưu qua REST API.
- Xác định được các thông tin cần đối chiếu khi **kiểm tra một tin nhắn**
  - Kênh gửi, mã tin nhắn và mã hội thoại giúp tìm đúng dữ liệu cần kiểm tra.
  - Thời điểm gửi, phản hồi từ API và thời điểm tin xuất hiện trên Portal giúp xác định bước nào mất nhiều thời gian.
  - Số lần tin xuất hiện trong lịch sử giúp phát hiện trường hợp một tin bị lưu lặp.
- Hiểu các giả định trong **dự toán chi phí** của nhóm tại khu vực Sydney
  - Nhóm dự kiến có 2 nhân viên hỗ trợ và khoảng 6.000 tin nhắn mỗi tháng.
  - Chi phí hạ tầng ước tính là **8,45 USD/tháng** trước thuế. Đây là số liệu phục vụ đề xuất dự án.
  - Với ngân sách đề xuất **10 USD/tháng**, hai mức cảnh báo 80% và 100% tương ứng với 8 USD và 10 USD.
- Cùng nhóm xác định các **tình huống cần theo dõi** trong quá trình kiểm thử
  - Khi một tin được gửi lại, kiểm tra xem hộp thư có hiển thị thêm bản trùng hay không.
  - Khi xử lý thất bại nhiều lần, kiểm tra nhật ký của hàm và các tin được chuyển sang **DLQ**.
  - Khi kết nối bị gián đoạn, mở lại hội thoại và đối chiếu với lịch sử đã lưu để kiểm tra có bỏ sót tin nào không.
