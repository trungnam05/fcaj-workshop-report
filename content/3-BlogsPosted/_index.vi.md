---
title: "Các bài blog đã đăng"
date: 2026-12-16
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Bốn bài viết dưới đây được các thành viên nhóm OmniInbox chia sẻ trên AWS Study Group VN. Hai bài đầu phân tích cách CloudFront phân phối nội dung và xử lý phản hồi từ API. Bài thứ ba so sánh chi phí của hai cấu hình backend serverless. Trong bài thứ tư, em chia sẻ cách chuyển lịch gửi báo cáo từ EC2 sang EventBridge Scheduler và AWS Lambda.

### [Blog 1 – CloudFront giảm tải cho máy chủ gốc như thế nào khi phát hành GTA VI?](3.1-blog1/)

Khi nhiều người cùng tải một trò chơi dung lượng lớn, mỗi lượt tải có cần truy xuất máy chủ gốc? Bài viết giải thích cách CloudFront tái sử dụng dữ liệu qua nhiều tầng bộ nhớ đệm và gộp các yêu cầu trùng nhau.

**Người đăng** Phạm Hoài Nam · [Xem bài gốc trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2348790899219202/)

### [Blog 2 – Vì sao API trả về HTML dù giao diện vẫn hoạt động?](3.2-blog2/)

Một yêu cầu tìm sản phẩm có thể nhận mã 200 kèm trang giao diện, dù API đã trả lỗi 404. Bài viết chỉ ra cách lần theo phản hồi khi Amazon S3 và API Gateway dùng chung một tên miền qua CloudFront.

**Người đăng** Khánh Duy · [Xem bài gốc trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2364832274281731/)

### [Blog 3 – Tối ưu chi phí backend serverless với 3 triệu yêu cầu mỗi tháng](3.3-blog3/)

Với cùng số lượt gọi, hai cấu hình cho ra dự toán 62,26 USD và 12,73 USD mỗi tháng. Bài viết phân tích bốn khoản giảm nhiều nhất và lý do chi phí DynamoDB lại tăng nhẹ.

**Người đăng** Nguyễn Đoàn Trường Vĩ · [Xem bài gốc trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2360273931404232/)

### [Blog 4 – Chuyển tác vụ định kỳ từ crontab trên EC2 sang EventBridge Scheduler và AWS Lambda](3.4-blog4/)

Nếu ba máy EC2 chạy cùng một tác vụ theo lịch, hộp thư có thể xuất hiện ba bản báo cáo giống nhau. Em trình bày cách đặt một lịch chung bằng EventBridge Scheduler và ngăn gửi trùng khi Lambda thử lại.

**Người đăng** Dương Trung Nam · [Xem bài gốc trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/posts/2376039456494346/)
