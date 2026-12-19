---
title: "Worklog Tuần 10"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

**30/11 – 05/12 · Thử kết nối EC2 từ Windows và tìm hiểu OmniInbox**

### Mục tiêu tuần 10

Thử đăng nhập EC2 từ máy cá nhân và tìm hiểu cách nhân viên theo dõi một hội thoại trong OmniInbox.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| T2–T5 | Đối chiếu địa chỉ máy, tên người dùng và tệp khóa với các tham số của lệnh SSH. | 30/11/2026 | 03/12/2026 | [EC2](https://000004.awsfcaj.com/) |
| T6 | Sắp xếp lại ghi chú về AWS Budgets, AWS Support và IAM để tra cứu trong lúc làm lab. | 04/12/2026 | 04/12/2026 | [Cloud Journey](https://cloudjourney.awsfcaj.com/1-explore/) |
| T6 | Thử SSH từ PowerShell và kiểm tra quyền đọc tệp `.pem` sau khi OpenSSH từ chối sử dụng khóa. | 04/12/2026 | 04/12/2026 | [EC2](https://000004.awsfcaj.com/) |
| T7 | Tìm hiểu tình huống hai nhân viên cùng mở một hội thoại và cần biết ai đang phụ trách trả lời. | 05/12/2026 | 05/12/2026 | OmniInbox |

### Kết quả đạt được tuần 10

Dòng cuối trong PowerShell là `Permission denied (publickey)`. Đọc lại các dòng phía trên, em thấy OpenSSH bỏ qua khóa vì một nhóm người dùng khác trên Windows vẫn có quyền đọc tệp. Sau lần chỉnh quyền đầu tiên, em vẫn chưa đăng nhập được.

Với OmniInbox, em bắt đầu từ góc nhìn của nhân viên trực hộp thư. Nếu tin mới chỉ xuất hiện sau khi tải lại trang, em cần biết hệ thống đã lưu tin lúc nào và đã gửi sự kiện cập nhật đến giao diện chưa. Đây là điểm em theo dõi khi [xem luồng xử lý ở tuần 11](../1.11-week11/).

<details>
<summary><strong>Tài liệu Cloud Journey liên quan</strong></summary>

- **Thực hành** · [EC2](https://000004.awsfcaj.com/) · [Session Manager](https://000058.awsfcaj.com/) · [Serverless chat](https://000117.awsfcaj.com/)

</details>
