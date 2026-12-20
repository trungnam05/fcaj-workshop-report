---
title: "Event 2"
date: 2026-12-12
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

## Bài thu hoạch “Cloud Mastery x FCAJ – CloudOps”

### Mục đích của sự kiện

Buổi workshop ngày 12/12/2026 do Đại học FPT và First Cloud AI Journey phối hợp tổ chức tại tầng 26, Bitexco Financial Tower. Bốn phiên chia sẻ xoay quanh công việc của một kỹ sư vận hành hệ thống trên AWS, từ lúc chuẩn bị phát hành một phiên bản mới đến khi xử lý sự cố ảnh hưởng đến người dùng.

### Danh sách diễn giả

| Diễn giả | Đơn vị | Chủ đề |
| --- | --- | --- |
| Duy Khánh | NAB | From Secure Code to Safe Release |
| Phuc Khang | FCAJ | Build, Heal, Break |
| Lê Lực và Duy Khiêm | LPC Co., Ltd và STYL Solutions | VPC Peering & Transit Gateway |
| Đỗ Hoàng Hiếu | LPC Co., Ltd | Collapse or Survive |

### Nội dung nổi bật

#### Từ lúc viết mã đến khi mở tính năng cho người dùng

Anh Duy Khánh chia sẻ cách dùng Snyk để phát hiện sớm các vấn đề bảo mật trong quá trình phát triển. Đến bước triển khai, nhóm có thể lần lượt cập nhật từng máy chủ (Rolling), chuẩn bị hai môi trường để chuyển đổi (Blue/Green) hoặc cho một phần nhỏ người dùng thử phiên bản mới trước (Canary).

Điểm em chú ý là thời điểm đưa mã nguồn lên hệ thống và thời điểm cho phép người dùng sử dụng tính năng có thể khác nhau. Với *feature flag*, nhóm có thể bật tính năng cho một nhóm nhỏ, theo dõi phản hồi rồi mới mở rộng phạm vi.

#### Kiểm tra khả năng phục hồi của hệ thống

Phiên *Build, Heal, Break* giới thiệu cách tạo môi trường thử nghiệm riêng cho từng pull request. Trong ví dụ của diễn giả, AWS Fault Injection Service (AWS FIS) chủ động dừng một tác vụ đang chạy trên Amazon ECS. Các tác vụ còn lại tiếp tục nhận yêu cầu trong khi ECS khởi chạy tác vụ thay thế.

Để đánh giá kết quả, em cần biết hệ thống hoạt động ra sao trước khi thử, dự đoán điều gì sẽ xảy ra lúc một tác vụ dừng và chọn chỉ số để kiểm tra dự đoán đó.

#### Kết nối các VPC trong hệ thống ngân hàng

Anh Lê Lực và anh Duy Khiêm dùng ví dụ ứng dụng ngân hàng trên điện thoại cần gọi dịch vụ thanh toán ở một VPC khác. Hai bên đã thiết lập VPC Peering nhưng yêu cầu vẫn có thể thất bại nếu chỉ một bên có đường định tuyến đến bên kia.

Với hai VPC, em có thể lần theo đường đi và đường về trên từng bảng định tuyến. Khi có nhiều VPC và tài khoản AWS, các diễn giả giới thiệu cách dùng Transit Gateway để quản lý kết nối tập trung.

#### Khi một vùng sẵn sàng gặp sự cố

Anh Đỗ Hoàng Hiếu đặt ra tình huống hệ thống chạy trên nhiều Availability Zone (AZ) nhưng người dùng vẫn gặp lỗi khi một AZ bị ảnh hưởng. Có trường hợp một số yêu cầu bị chậm hoặc thất bại trong khi các phép kiểm tra sức khỏe vẫn báo bình thường. Đây là một ví dụ về *gray failure*.

Phiên này cũng đề cập đến việc chuẩn bị sẵn năng lực xử lý ở các AZ còn lại và dùng ARC Zonal Shift để chuyển lưu lượng ra khỏi AZ gặp sự cố.

### Những kiến thức học được

- Khi phát hành tính năng, em cần xác định trước dấu hiệu nào cho thấy nên tạm dừng hoặc quay lại phiên bản cũ.
- Khi kiểm tra kết nối giữa hai VPC, em cần xem đường định tuyến ở cả hai phía và kiểm tra Security Group của dịch vụ đích.
- Để biết người dùng có bị ảnh hưởng hay không, em cần xem thêm tỷ lệ yêu cầu lỗi và thời gian phản hồi bên cạnh trạng thái của máy chủ.

### Ứng dụng vào công việc

Khi triển khai một phiên bản mới, em sẽ so sánh thời gian phản hồi và tỷ lệ lỗi của hệ thống trước và sau khi cập nhật. Nếu phát hiện dấu hiệu bất thường, em sẽ kiểm tra nhật ký hệ thống để tìm nguyên nhân và đánh giá mức độ ảnh hưởng đến người dùng.

### Trải nghiệm khi tham gia sự kiện

Phần em dễ liên hệ nhất với những bài lab đã học là ví dụ về VPC Peering. Khi nhìn hai bảng định tuyến đặt cạnh nhau, em hiểu vì sao phải kiểm tra cả chiều phản hồi dù yêu cầu đã đi đến đúng dịch vụ.

Kỷ niệm đáng nhớ nhất của em trong buổi workshop là trò chơi **“Đồng lòng diệt Boss”**. Cuối buổi, em cùng các bạn trong hội trường trả lời những câu hỏi về các chủ đề vừa được chia sẻ để hạ Boss. Khi ban tổ chức công bố kết quả, em rất vui vì đã **lọt vào top 5** và được nhận quà từ chương trình.

{{< event-photo src="cloudops-trung-nam.jpg" width="800" caption="Em cùng các bạn nhận quà sau trò chơi “Đồng lòng diệt Boss” tại Cloud Mastery x FCAJ ngày 12/12/2026." >}}
