---
title: "Worklog Tuần 10"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10

- Theo dõi phần xác thực và phân quyền mà nhóm triển khai cho OmniInbox.
- Chuẩn bị các tình huống kiểm tra và xác định thông tin cần ghi nhận khi có lỗi.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu luồng đăng nhập của nhân viên trên Portal<br>&emsp;+ Amazon Cognito User Pool<br>&emsp;+ App Client<br>&emsp;+ Thông tin phiên đăng nhập | 30/11/2026 | 30/11/2026 | [Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools.html) |
| 3 | - Chuẩn bị tình huống kiểm tra đăng nhập<br>&emsp;+ Tài khoản hợp lệ<br>&emsp;+ Sai thông tin đăng nhập<br>&emsp;+ Phiên đăng nhập hết hạn | 01/12/2026 | 01/12/2026 | [Đăng nhập với Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-authentication-flow-methods.html) |
| 4 | - Tìm hiểu cách nhóm quản lý cấu hình ứng dụng<br>&emsp;+ Các tham số mà Lambda cần đọc<br>&emsp;+ Quyền truy cập Parameter Store<br>- Xác định thông tin cần che khi chụp màn hình | 02/12/2026 | 02/12/2026 | [SSM Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html) |
| 5 | - Đối chiếu chức năng của Lambda với quyền truy cập<br>&emsp;+ Ghi nhật ký vào CloudWatch<br>&emsp;+ Đọc tin từ SQS<br>&emsp;+ Lưu dữ liệu vào DynamoDB | 03/12/2026 | 03/12/2026 | [IAM Role cho Lambda](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html) |
| 6 | - Chuẩn bị cách ghi nhận kết quả kiểm thử<br>&emsp;+ Dữ liệu đầu vào và thao tác thực hiện<br>&emsp;+ Kết quả mong đợi<br>&emsp;+ Phản hồi của hệ thống và ảnh minh chứng | 04/12/2026 | 04/12/2026 | [Kiểm thử ứng dụng serverless](https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html) |

### Kết quả đạt được tuần 10

- Hiểu quy trình **xác thực nhân viên** trong OmniInbox
  - Nhân viên đăng nhập trên Portal bằng tài khoản do nhóm quản lý trong **Amazon Cognito**.
  - Sau khi đăng nhập, ứng dụng sử dụng token để truy cập các API yêu cầu xác thực.
- Phân biệt được kết quả mong đợi của các **tình huống đăng nhập**
  - Với thông tin hợp lệ, nhân viên có thể mở hộp thư và xem danh sách hội thoại.
  - Với mật khẩu sai, ứng dụng cần báo lỗi và giữ người dùng ở màn hình đăng nhập.
  - Khi phiên hết hạn, em cần kiểm tra cách ứng dụng làm mới phiên hoặc yêu cầu đăng nhập lại.
- Hiểu cách nhóm bảo vệ **thông tin cấu hình**
  - Các thông tin nhạy cảm như token của Telegram được quản lý trong **Parameter Store**.
  - Khi chụp ảnh minh chứng, em chỉ cần thể hiện trạng thái cấu hình và che các giá trị nhạy cảm.
- Biết cách đối chiếu **quyền IAM** khi một chức năng gặp lỗi
  - Hàm tiếp nhận cần quyền gửi tin vào hàng đợi. Hàm xử lý cần quyền đọc tin và ghi dữ liệu vào bảng tương ứng.
  - Nếu chưa thấy nhật ký, em cần kiểm tra hàm đã được gọi hay chưa và vai trò thực thi có quyền ghi vào CloudWatch Logs hay không.
- Xác định được nội dung cần ghi trong **bảng kết quả kiểm thử**
  - Mỗi trường hợp cần có thao tác, kết quả mong đợi và kết quả thực tế để các thành viên có thể kiểm tra lại.
  - Khi có lỗi, em ghi thêm thời điểm, thông báo trên giao diện và mã yêu cầu nếu có để tra cứu nhật ký.
  - Chỉ đánh dấu đạt sau khi đối chiếu kết quả với yêu cầu của từng trường hợp.
