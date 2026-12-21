---
title: "Tự đánh giá"
date: 2026-12-04
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Từ **26/08/2026 đến 05/12/2026**, tôi thực tập tại **Công ty TNHH Amazon Web Services Việt Nam** trong chương trình **AWS First Cloud AI Journey**. Khi cùng nhóm xây dựng **LegalAI**, tôi có dịp áp dụng những gì đã học về khoa học dữ liệu tại **Trường Đại học Nguyễn Tất Thành** vào việc xử lý văn bản tiếng Việt.

Qua các lần kiểm thử, tôi học được cách tìm nguyên nhân khi LegalAI trả lời sai. Trước hết, tôi kiểm tra xem Qdrant có tìm đúng điều khoản hay không. Nếu đã đúng, tôi đối chiếu câu trả lời của Nova Lite với văn bản gốc để xem mô hình có diễn giải sai ý nào không.

Tôi chủ động tìm tài liệu, trao đổi với các bạn khi gặp vướng mắc và cố gắng hoàn thành phần việc đúng hạn. Tôi cần luyện thêm cách trình bày kết quả. Khi báo cáo tiến độ, tôi muốn giải thích ngắn gọn vấn đề ảnh hưởng đến người dùng ra sao trước khi đi vào chi tiết kỹ thuật.

### Tự đánh giá theo từng tiêu chí

| STT | Tiêu chí | Mô tả | Tốt | Khá | Trung bình |
| --- | --- | --- | --- | --- | --- |
| 1 | Kiến thức và kỹ năng chuyên môn | Vận dụng kiến thức và sử dụng công cụ để hoàn thành công việc. | ☐ | ✅ | ☐ |
| 2 | Khả năng học hỏi | Tiếp thu kiến thức mới và áp dụng vào bài thực hành. | ☐ | ✅ | ☐ |
| 3 | Sự chủ động | Tự tìm tài liệu và nhận việc khi thấy nhóm cần hỗ trợ. | ✅ | ☐ | ☐ |
| 4 | Tinh thần trách nhiệm | Hoàn thành đúng hạn và kiểm tra chất lượng trước khi bàn giao. | ✅ | ☐ | ☐ |
| 5 | Kỷ luật | Tuân thủ giờ giấc, nội quy và quy trình làm việc. | ✅ | ☐ | ☐ |
| 6 | Tinh thần cầu tiến | Lắng nghe góp ý và điều chỉnh cách làm. | ✅ | ☐ | ☐ |
| 7 | Giao tiếp | Trình bày ý tưởng và báo cáo tiến độ rõ ràng. | ☐ | ☐ | ✅ |
| 8 | Hợp tác nhóm | Phối hợp với các thành viên khi thực hiện công việc chung. | ☐ | ✅ | ☐ |
| 9 | Ứng xử chuyên nghiệp | Tôn trọng đồng nghiệp, đối tác và môi trường làm việc. | ✅ | ☐ | ☐ |
| 10 | Giải quyết vấn đề | Xác định nguyên nhân và đề xuất cách xử lý. | ☐ | ✅ | ☐ |
| 11 | Đóng góp cho dự án | Đề xuất cải tiến và đóng góp vào kết quả chung của nhóm. | ✅ | ☐ | ☐ |
| 12 | Đánh giá chung | Nhìn lại toàn bộ kỳ thực tập. | ✅ | ☐ | ☐ |

### Những việc tôi muốn cải thiện

* **Giao tiếp.** Khi báo cáo, tôi sẽ nói rõ việc đã làm, kết quả kiểm tra và phần còn vướng. Với lỗi trả lời sai, tôi sẽ đưa ra một câu hỏi cụ thể kèm đoạn nguồn để mọi người dễ theo dõi.
* **Phối hợp với nhóm.** Trước khi nối giao diện với API, tôi sẽ cùng các bạn thống nhất dữ liệu gửi đi, kết quả trả về và cách hiển thị khi có lỗi.
* **Tìm nguyên nhân gây chậm.** Tôi muốn dùng nhật ký CloudWatch để đo riêng thời gian truy vấn Qdrant và thời gian gọi Bedrock. Nhờ đó, tôi có thể xác định bước nào cần cải thiện trước.
