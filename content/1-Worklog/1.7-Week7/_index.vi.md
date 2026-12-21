---
title: "Worklog Tuần 7"
date: 2026-10-19
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu

Tôi muốn kiểm tra xem hệ thống có tìm được điều khoản phù hợp khi câu hỏi dùng từ khác với tài liệu hay không.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Tạo collection trong Qdrant, đặt số chiều của vector và chọn độ tương đồng cosine. | 19/10/2026 | 19/10/2026 | Qdrant Documentation |
| 3 | Chuyển từng đoạn thành vector và lưu vào Qdrant cùng nội dung và thông tin nguồn. | 20/10/2026 | 21/10/2026 | GitHub Repository |
| 4 | Chuyển câu hỏi thành vector rồi lấy các đoạn gần nhất theo điểm tương đồng (Top K). | 22/10/2026 | 22/10/2026 | Qdrant Python Client Docs |
| 5 | Soạn hướng dẫn để mô hình chỉ dùng những đoạn tìm được khi trả lời. | 23/10/2026 | 24/10/2026 | Prompt Engineering Guide |
| 6 | Chạy thử toàn bộ quy trình với bộ câu hỏi nội bộ của nhóm. | 25/10/2026 | 25/10/2026 | GitHub Repository |

### Kết quả

Bản thử nghiệm đầu tiên đã trả lời được một số câu hỏi dựa trên các quy định liên quan. Tôi có thể xem lại cả đoạn mà Qdrant tìm thấy lẫn câu trả lời của mô hình để kiểm tra từng bước.
