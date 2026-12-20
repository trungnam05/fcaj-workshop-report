---
title: "Event 3"
date: 2026-12-19
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

## Bài thu hoạch “The Software Factory”

### Mục đích của sự kiện

Ngày 19/12/2026, em tham dự workshop *The Software Factory* do AWS FCAJ và DurrowJones tổ chức tại văn phòng AWS TP. Hồ Chí Minh. Với chủ đề *From Coding Agents towards the Software Factory*, hai diễn giả cùng người tham dự thảo luận về những công việc kỹ sư phần mềm cần đảm nhận khi AI có thể viết phần lớn mã nguồn.

### Danh sách diễn giả

| Diễn giả | Chức vụ | Đơn vị |
| --- | --- | --- |
| Anurag (Anu) | CEO | DurrowJones |
| Nguyễn Hoài Nhân | AI Engineering Lead | DurrowJones |

### Nội dung nổi bật

#### Giao việc cho coding agent

Một ví dụ trên slide so sánh hai cách yêu cầu AI sửa chức năng thanh toán. Với yêu cầu “cải thiện phần thanh toán”, rất khó xác định lúc nào công việc đã xong. Khi có sẵn bộ kiểm thử, người lập trình có thể yêu cầu agent sửa lỗi, chạy lại các bài kiểm thử, đọc kết quả và dừng khi toàn bộ bài kiểm thử trong phạm vi đó đều đạt.

Điều em rút ra là người giao việc cần xác định trước điều kiện dừng và cung cấp đúng thông tin mà agent cần để thực hiện nhiệm vụ.

#### Năm vấn đề cần cân nhắc khi sử dụng AI

Các diễn giả phân tích năm cặp yếu tố mà nhóm phát triển cần cân nhắc khi quyết định giao bao nhiêu công việc cho AI.

| Yếu tố | Câu hỏi cần đặt ra |
| --- | --- |
| Tốc độ và chất lượng | Mã nguồn viết nhanh nhưng khó bảo trì sẽ ảnh hưởng thế nào đến lần sửa tiếp theo? |
| Tự chủ và kiểm soát | Việc nào agent được tự thực hiện, việc nào cần con người phê duyệt? |
| Tạo mã và kiểm chứng | Ai sẽ kiểm tra kết quả một cách độc lập? |
| Khả năng và an toàn | Agent cần quyền truy cập đến đâu để hoàn thành nhiệm vụ? |
| Năng suất và học hỏi | Người mới đi làm sẽ rèn kỹ năng phát hiện lỗi bằng cách nào nếu giao hết phần thực hành cho AI? |

#### Quy trình phát triển phần mềm tại DurrowJones

Trong mô hình Software Factory được giới thiệu, nhóm viết yêu cầu và các tình huống cần kiểm tra. Mỗi agent làm việc trong một môi trường riêng. Các bước kiểm tra tự động giúp phát hiện sớm những thay đổi chưa đạt yêu cầu trước khi chuyển cho người phụ trách xem xét. Phía nghiệp vụ cũng tham gia phê duyệt kết quả trước khi phát hành.

#### Bài toán hoàn tiền một phần đơn hàng

Một khách hàng trả lại món hàng có giá niêm yết **20 USD**. Nếu món hàng được giảm 10%, khách thực tế đã trả **18 USD**. Trong ví dụ của diễn giả, cả 12 bài kiểm thử đều đạt nhưng mới kiểm chứng được hai trong bốn tiêu chí nghiệm thu. Hệ thống vẫn tính tiền hoàn theo giá niêm yết và trả thừa 2 USD.

### Những kiến thức học được

- **Tư duy hệ thống.** Một yêu cầu hoàn tiền có thể ảnh hưởng đến thanh toán, tồn kho, sổ giao dịch và thông báo cho khách hàng.
- **Phán đoán kỹ thuật.** Em cần đối chiếu từng tiêu chí nghiệm thu với dữ liệu kiểm thử. Số bài kiểm thử đạt chưa cho biết những trường hợp nào còn bị bỏ sót.
- **Trách nhiệm vận hành.** Khi bàn giao, em cần ghi lại những gì đã triển khai, lý do chọn phương án đó và cách xử lý khi có sự cố.

### Ứng dụng vào công việc

Khi nhờ AI hỗ trợ viết một chức năng, em sẽ chuẩn bị trước một vài tình huống có đầu vào và kết quả mong đợi. Với bài toán trên, em sẽ kiểm tra thêm trường hợp khách bấm nút hoàn tiền hai lần. Dù có hai yêu cầu gửi đến, hệ thống chỉ được ghi nhận một lần hoàn tiền cho cùng giao dịch.

### Trải nghiệm khi tham gia sự kiện

Phần khiến em suy nghĩ nhiều nhất là câu hỏi về cách học lập trình khi đã có AI hỗ trợ. Nếu chỉ xem kết quả cuối cùng, em có thể bỏ qua lý do khiến chương trình chạy sai. Với ví dụ hoàn tiền, việc tự tính số tiền khách thực trả giúp em phát hiện ngay điểm bất hợp lý dù tất cả bài kiểm thử đều đạt. Đây cũng là thói quen em muốn giữ khi làm các bài tập sau này.

{{< event-photo src="software-factory-trung-nam.jpg" width="480" caption="Em tại workshop The Software Factory ngày 19/12/2026." >}}
