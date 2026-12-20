---
title: "Worklog Tuần 7"
date: 2026-11-09
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7

- Tìm hiểu cách các thành phần trong ứng dụng trao đổi dữ liệu và xử lý tin nhắn khi có lỗi.
- Phân biệt cách gọi REST API với cách gửi, nhận tin qua kết nối WebSocket.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu kiến trúc hướng sự kiện<br>&emsp;+ Xử lý đồng bộ và bất đồng bộ<br>&emsp;+ Vai trò của bên gửi và bên nhận<br>&emsp;+ Amazon SQS và Amazon SNS | 09/11/2026 | 09/11/2026 | [SQS & SNS](https://000077.awsfcaj.com/vi/)<br>[Book Store – SQS & SNS](https://000083.awsfcaj.com/vi/) |
| 3 | - Tìm hiểu cách Lambda xử lý tin trong hàng đợi SQS<br>&emsp;+ Standard Queue và FIFO Queue<br>&emsp;+ Visibility Timeout<br>&emsp;+ Message Retention Period<br>&emsp;+ Dead-Letter Queue (DLQ)<br>- Xem cách xử lý khi một tin được nhận nhiều lần | 10/11/2026 | 10/11/2026 | [SQS & SNS](https://000077.awsfcaj.com/vi/)<br>[AWS Lambda](https://000078.awsfcaj.com/vi/) |
| 4 | - Tìm hiểu Amazon API Gateway<br>&emsp;+ Resource và Method<br>&emsp;+ Lambda Proxy Integration<br>&emsp;+ Stage và Deployment<br>- Tìm hiểu CORS và cách xác thực bằng Cognito | 11/11/2026 | 11/11/2026 | [API Gateway](https://000079.awsfcaj.com/vi/)<br>[Amazon Cognito](https://000141.awsfcaj.com/vi/) |
| 5 | - Tìm hiểu WebSocket API<br>&emsp;+ Thiết lập kết nối hai chiều<br>&emsp;+ Route và Connection ID<br>&emsp;+ Đóng kết nối<br>- So sánh cách cập nhật dữ liệu qua REST và WebSocket | 12/11/2026 | 12/11/2026 | [WebSocket API](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api.html)<br>[Serverless Chat](https://000117.awsfcaj.com/vi/) |
| 6 | - Tìm hiểu luồng gửi và nhận tin nhắn trong ứng dụng chat<br>&emsp;+ Lưu thông tin kết nối vào DynamoDB<br>&emsp;+ Xử lý tin nhắn bằng Lambda<br>&emsp;+ Gửi dữ liệu đến đúng người nhận<br>&emsp;+ Xử lý khi người dùng kết nối lại | 13/11/2026 | 13/11/2026 | [Serverless Chat](https://000117.awsfcaj.com/vi/)<br>[Amazon DynamoDB](https://000060.awsfcaj.com/vi/) |

### Kết quả đạt được tuần 7

- Phân biệt được **xử lý đồng bộ và bất đồng bộ** qua thao tác gửi tin nhắn
  - Khi xử lý đồng bộ, bên gửi chờ bên nhận xử lý yêu cầu và trả về kết quả.
  - Khi xử lý bất đồng bộ, hệ thống có thể xác nhận đã tiếp nhận yêu cầu rồi chuyển công việc vào hàng đợi để xử lý tiếp.
  - Vì vậy, khi kiểm tra một tin nhắn, em cần phân biệt thời điểm hệ thống tiếp nhận tin và thời điểm người nhận nhìn thấy tin.
- Hiểu được vai trò của **Amazon SQS** và **Amazon SNS**
  - **SQS** lưu tin trong hàng đợi để bên xử lý có thể nhận dần khi lượng tin tăng cao.
  - **SNS** chuyển thông báo từ một chủ đề đến các bên đã đăng ký nhận, chẳng hạn địa chỉ email hoặc hàng đợi SQS.
  - Một thông báo có thể được gửi đến nhiều hàng đợi để từng chức năng xử lý độc lập.
- Phân biệt được hai loại **hàng đợi SQS**
  - **Standard Queue** hỗ trợ lưu lượng lớn. Một tin có thể được nhận nhiều lần hoặc đến khác thứ tự gửi.
  - **FIFO Queue** duy trì thứ tự tin trong cùng một nhóm và hỗ trợ loại bỏ các yêu cầu gửi trùng.
- Nắm được các mốc thời gian khi xử lý một tin nhắn
  - **Visibility Timeout** là khoảng thời gian tin tạm ẩn sau khi được nhận để xử lý.
  - Nếu quá trình xử lý thất bại và tin chưa bị xóa, tin có thể xuất hiện lại khi hết thời gian ẩn.
  - **Message Retention Period** quy định thời gian hàng đợi giữ tin trước khi tin hết hạn.
- Hiểu cách phối hợp **Lambda, SQS và DLQ** khi có lỗi
  - Lambda đọc tin theo lô và xóa các tin đã xử lý thành công khỏi hàng đợi khi tích hợp với SQS.
  - Khi một tin liên tục gặp lỗi và vượt giới hạn nhận đã cấu hình, SQS có thể chuyển tin sang **Dead-Letter Queue** để kiểm tra riêng.
  - Trước khi xử lý lại, em cần xem nguyên nhân lỗi và kiểm tra xem dữ liệu đã được lưu ở lần xử lý trước hay chưa.
- Nắm được cách một yêu cầu đi qua **Amazon API Gateway**
  - **Resource** xác định đường dẫn. **Method** quy định thao tác như GET để đọc hoặc POST để gửi dữ liệu.
  - Với **Lambda Proxy Integration**, API Gateway chuyển thông tin yêu cầu đến Lambda và nhận phản hồi từ hàm.
  - **Deployment** ghi lại cấu hình API tại thời điểm triển khai. **Stage** cho phép ứng dụng gọi phiên bản đã triển khai.
  - **Cognito Authorizer** kiểm tra token người dùng. **CORS** quy định khi nào trình duyệt được phép đọc phản hồi từ một nguồn khác.
- Phân biệt được **REST API và WebSocket API** trong ứng dụng chat
  - Ứng dụng có thể gọi REST API để tải danh sách hội thoại hoặc xem lại lịch sử tin nhắn.
  - WebSocket duy trì kết nối hai chiều để máy chủ chủ động gửi tin mới khi người dùng đang mở hộp thư.
- Hiểu cách quản lý **kết nối WebSocket**
  - Khi người dùng kết nối, ứng dụng có thể lưu **Connection ID** cùng mã người dùng vào DynamoDB.
  - Lambda tra cứu kết nối của người nhận trước khi gửi dữ liệu qua API Gateway.
  - Khi người dùng mở lại ứng dụng, hệ thống cần cập nhật kết nối mới và xử lý các kết nối đã hết hiệu lực.
