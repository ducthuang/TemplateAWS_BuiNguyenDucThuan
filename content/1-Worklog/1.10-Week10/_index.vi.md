---
title: "Worklog Tuần 10"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Rà soát chất lượng câu trả lời của hệ thống RAG, kiểm tra nguồn tham khảo và độ tin cậy của kết quả.
* Phối hợp cải tiến cơ chế phản hồi người dùng, thống kê quản trị và xử lý các lỗi phát sinh trong quá trình tích hợp hệ thống.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                                  | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------- |
| 2   | - Rà soát chất lượng câu trả lời trên đa dạng kịch bản kiểm thử (câu hỏi tra cứu trực tiếp, câu hỏi tình huống, câu hỏi ngoài phạm vi dữ liệu) <br>                                                       | 16/11/2026   | 16/11/2026      | Hệ thống LegalAI Staging      |
| 3   | - Kiểm tra tính chính xác của nguồn tham khảo đính kèm (tên văn bản, điều khoản trích dẫn) đối chiếu với văn bản gốc <br>                                                                                  | 17/11/2026   | 17/11/2026      | Kho tài liệu pháp lý          |
| 4   | - Phối hợp với nhóm cải tiến cơ chế phản hồi người dùng (đánh giá Thích/Không thích, góp ý chi tiết) và lưu trữ dữ liệu phục vụ theo dõi chất lượng <br>                                                    | 18/11/2026   | 19/11/2026      | GitHub Repository             |
| 5   | - Hoàn thiện luồng thống kê trên trang quản trị (Admin Dashboard): tổng số lượt truy vấn, tỷ lệ hài lòng và danh sách tài liệu được tra cứu nhiều <br>                                                     | 20/11/2026   | 20/11/2026      | GitHub Repository             |
| 6   | - Xử lý các lỗi phát sinh trong quá trình tích hợp hệ thống (timeout khi gọi Amazon Bedrock, giới hạn tần suất request, xử lý ngoại lệ khi không tìm thấy tài liệu phù hợp) <br>                          | 21/11/2026   | 22/11/2026      | AWS CloudWatch / Logs         |


### Kết quả đạt được tuần 10:

* Đảm bảo độ tin cậy và tính minh bạch cao cho câu trả lời: mọi phản hồi đều đính kèm trích dẫn điều khoản chính xác và tự động từ chối trả lời khi thiếu căn cứ pháp lý.

* Hoàn thiện cơ chế ghi nhận phản hồi người dùng và hệ thống thống kê quản trị trực quan trên Admin Dashboard.

* Xử lý triệt để các lỗi ngoại lệ trong quá trình tích hợp giữa Backend, Qdrant Cloud và Amazon Bedrock.