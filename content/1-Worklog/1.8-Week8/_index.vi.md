---
title: "Worklog Tuần 8"
date: 2026-11-16
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

**16/11 – 20/11 · Giám sát ứng dụng chat và quản lý hạ tầng**

### Mục tiêu tuần 8

Tìm cách kiểm tra riêng việc tải lịch sử và nhận tin mới. So sánh cách triển khai và theo dõi chi phí của một ứng dụng.

### Công việc trong tuần

*Ngày đọc và ôn tập được ước lượng theo tuần.*

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| T2 | Xem cách dùng log và dấu vết truy vấn để theo dõi một yêu cầu qua nhiều dịch vụ. | 16/11/2026 | 16/11/2026 | [CloudWatch & X-Ray](https://000085.awsfcaj.com/) |
| T3 | So sánh thao tác mở lịch sử hội thoại với việc nhận tin mới qua WebSocket. | 17/11/2026 | 17/11/2026 | [Serverless chat](https://000117.awsfcaj.com/) |
| T4 | Đọc ví dụ phân tích chi phí theo dịch vụ và số giờ sử dụng. | 18/11/2026 | 18/11/2026 | [Glue & Athena](https://000040.awsfcaj.com/) |
| T5 | So sánh việc chuyển máy ảo và chuyển cơ sở dữ liệu. Xem cách kiểm tra dữ liệu sau khi chuyển. | 19/11/2026 | 19/11/2026 | [DMS & SCT](https://000043.awsfcaj.com/) |
| T6 | Đối chiếu cấu hình trên Console với ví dụ CloudFormation và CDK. Xem thêm cách triển khai container trên ECS. | 20/11/2026 | 20/11/2026 | [AWS CDK](https://000038.awsfcaj.com/) |

### Kết quả đạt được tuần 8

Một trang chat vẫn có thể tải được lịch sử dù kết nối nhận tin mới đã ngắt. Vì vậy, em tách thành hai lần kiểm tra. Đầu tiên, mở hội thoại để xem các tin đã lưu. Sau đó, giữ nguyên cửa sổ và gửi một tin mới từ phía bên kia.

Với bài chuyển dữ liệu, ngoài số bản ghi ở hai phía, em còn muốn đọc lại một đơn hàng từ ứng dụng. Còn với CDK, em có thể đối chiếu cấu hình giữa hai môi trường ngay trong mã nguồn. Tuần này em tìm hiểu các ví dụ qua tài liệu.

<details>
<summary><strong>Tài liệu Cloud Journey liên quan</strong></summary>

- **Di chuyển và khôi phục** · [VM Import/Export](https://000014.awsfcaj.com/) · [DMS & SCT](https://000043.awsfcaj.com/) · [Elastic Disaster Recovery](https://000100.awsfcaj.com/)
- **Hạ tầng dưới dạng mã** · [CloudFormation](https://000037.awsfcaj.com/) · [CDK](https://000038.awsfcaj.com/) · [Advanced CDK](https://000076.awsfcaj.com/) · [IaC](https://000102.awsfcaj.com/) · [AWS Toolkit for VS Code](https://000087.awsfcaj.com/)
- **Dự phòng máy chủ** · [EBS Multi-Attach](https://100000.awsfcaj.com/) · [EBS & SSM](https://100001.awsfcaj.com/) · [Windows clustering](https://100002.awsfcaj.com/) · [SQL Server 2019](https://100003.awsfcaj.com/) · [SQL Server 2022](https://100004.awsfcaj.com/)
- **Chi phí** · [Savings Plans & RI](https://000042.awsfcaj.com/) · [Cost analysis](https://000034.awsfcaj.com/) · [Glue & Athena](https://000040.awsfcaj.com/)
- **Quản lý tài liệu** · [CRUD](https://000133.awsfcaj.com/) · [Amplify](https://000134.awsfcaj.com/) · [API Gateway](https://000135.awsfcaj.com/) · [SAM](https://000136.awsfcaj.com/) · [CloudFront](https://000137.awsfcaj.com/) · [Search](https://000138.awsfcaj.com/) · [DevOps](https://000139.awsfcaj.com/) · [Quản lý tài liệu](https://000140.awsfcaj.com/)
- **Ứng dụng web** · [Serverless APIs](https://000066.awsfcaj.com/) · [Serverless chat](https://000117.awsfcaj.com/) · [Elastic Beanstalk](https://000112.awsfcaj.com/) · [CDK Pipelines](https://000113.awsfcaj.com/) · [WordPress](https://000021.awsfcaj.com/) · [WordPress & EC2](https://000091.awsfcaj.com/)
- **Container** · [Lightsail](https://000046.awsfcaj.com/) · [ECS & Fargate](https://000067.awsfcaj.com/) · [CDK](https://000118.awsfcaj.com/) · [DevOps](https://000152.awsfcaj.com/) · [Kubernetes](https://000126.awsfcaj.com/) · [EKS Blueprints](https://000065.awsfcaj.com/) · [EKS CI/CD](https://000062.awsfcaj.com/) · [OpenShift](https://000071.awsfcaj.com/)

</details>
