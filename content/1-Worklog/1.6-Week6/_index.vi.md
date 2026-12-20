---
title: "Worklog Tuần 6"
date: 2026-11-02
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6

- Tìm hiểu cách bảo vệ dữ liệu và quản lý thông tin cấu hình của ứng dụng.
- Nắm được quy trình đăng nhập với Amazon Cognito và cách tra cứu hoạt động trên AWS CloudTrail.

### Các công việc cần triển khai trong tuần này

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu cách bảo vệ dữ liệu trên AWS<br>&emsp;+ Mã hóa dữ liệu khi lưu trữ<br>&emsp;+ Mã hóa dữ liệu khi truyền qua mạng<br>&emsp;+ Quản lý khóa bằng AWS KMS | 02/11/2026 | 02/11/2026 | [AWS KMS](https://000033.awsfcaj.com/vi/)<br>[S3 Security](https://000069.awsfcaj.com/vi/) |
| 3 | - Tìm hiểu cách quản lý cấu hình ứng dụng<br>&emsp;+ String, StringList và SecureString<br>&emsp;+ Quyền truy cập từng tham số<br>&emsp;+ Cách đặt tên theo môi trường<br>- So sánh Parameter Store và Secrets Manager | 03/11/2026 | 03/11/2026 | [Parameter Store](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html)<br>[AWS Secrets Manager](https://000096.awsfcaj.com/vi/) |
| 4 | - Tìm hiểu Amazon Cognito<br>&emsp;+ User Pool và Identity Pool<br>&emsp;+ App Client<br>&emsp;+ Chính sách mật khẩu<br>&emsp;+ Xác thực đa yếu tố (MFA) | 04/11/2026 | 04/11/2026 | [Amazon Cognito](https://000141.awsfcaj.com/vi/) |
| 5 | - Tìm hiểu cách duy trì phiên đăng nhập<br>&emsp;+ Cấu trúc JSON Web Token (JWT)<br>&emsp;+ ID Token và Access Token<br>&emsp;+ Refresh Token<br>- Xem cách API kiểm tra quyền truy cập | 05/11/2026 | 05/11/2026 | [Cognito Tokens](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html)<br>[API Gateway](https://000079.awsfcaj.com/vi/) |
| 6 | - Tìm hiểu cách tra cứu hoạt động trên AWS CloudTrail<br>&emsp;+ Event History<br>&emsp;+ Management Events và Data Events<br>&emsp;+ Lưu nhật ký vào Amazon S3<br>- Phân biệt CloudTrail và CloudWatch | 06/11/2026 | 06/11/2026 | [CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html)<br>[Amazon CloudWatch](https://000008.awsfcaj.com/vi/) |

### Kết quả đạt được tuần 6

- Phân biệt được hai trường hợp cần **mã hóa dữ liệu**
  - **Encryption at Rest** bảo vệ dữ liệu đang lưu trên ổ đĩa, trong cơ sở dữ liệu hoặc trong S3.
  - **Encryption in Transit** bảo vệ dữ liệu trên đường truyền. Ví dụ, khi đăng nhập, trình duyệt gửi thông tin đến máy chủ qua HTTPS.
- Hiểu vai trò của **AWS Key Management Service (KMS)**
  - AWS KMS giúp tạo và quản lý khóa mã hóa cho các dịch vụ AWS.
  - Khi cấp quyền, em cần phân biệt người được quản lý khóa với người được sử dụng khóa để mã hóa hoặc giải mã dữ liệu.
- Biết cách lưu cấu hình ứng dụng trong **Systems Manager Parameter Store**
  - **String** lưu một giá trị dạng văn bản, chẳng hạn tên bảng dữ liệu.
  - **StringList** lưu danh sách các giá trị được phân cách bằng dấu phẩy.
  - **SecureString** dùng AWS KMS để mã hóa thông tin nhạy cảm.
  - Cách đặt tên theo đường dẫn giúp tách tham số của môi trường thử nghiệm và môi trường chính thức, đồng thời thuận tiện khi phân quyền.
- Phân biệt được **Parameter Store** và **Secrets Manager**. Parameter Store phù hợp với cấu hình ứng dụng. Khi cần tự động thay đổi mật khẩu cơ sở dữ liệu theo lịch, em có thể dùng Secrets Manager.
- Nắm được các thành phần của **Amazon Cognito**
  - **User Pool** quản lý tài khoản và xác thực người dùng khi đăng nhập.
  - **App Client** xác định cách ứng dụng tương tác với User Pool và phương thức đăng nhập được hỗ trợ.
  - **Identity Pool** có thể cấp thông tin xác thực AWS tạm thời để ứng dụng truy cập tài nguyên theo quyền được cấp.
  - **MFA** bổ sung một bước xác minh khi người dùng đăng nhập bằng mật khẩu.
- Hiểu được cách ứng dụng duy trì **phiên đăng nhập**
  - **ID Token** chứa thông tin về người đã đăng nhập, chẳng hạn mã người dùng và địa chỉ email nếu được cấp quyền đọc.
  - **Access Token** thể hiện phạm vi truy cập mà ứng dụng có thể sử dụng khi gọi API.
  - **Refresh Token** cho phép ứng dụng lấy token mới khi phiên làm mới còn hiệu lực.
  - Với **JWT**, em biết phân biệt phần thông tin định dạng, phần dữ liệu và chữ ký. API cần kiểm tra tính hợp lệ của token trước khi xử lý yêu cầu.
- Biết cách tra cứu thay đổi trên tài khoản bằng **AWS CloudTrail**
  - **Event History** giúp tra cứu người thực hiện, thời điểm và thao tác quản lý trong Region đang xem.
  - **Management Events** ghi nhận thao tác quản lý tài nguyên, ví dụ thay đổi cấu hình một hàm Lambda.
  - **Data Events** ghi nhận các thao tác trên dữ liệu như đọc một đối tượng S3 khi đã bật ghi nhận cho tài nguyên đó.
  - Khi cần lưu nhật ký lâu dài, có thể cấu hình **Trail** để chuyển tệp nhật ký đến S3.
- Biết lựa chọn công cụ khi tìm nguyên nhân sự cố. Em dùng **CloudWatch** để xem thời điểm hàm bắt đầu báo lỗi và **CloudTrail** để kiểm tra những thay đổi cấu hình gần thời điểm đó.
