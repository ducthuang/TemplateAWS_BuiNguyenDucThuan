---
title: "Worklog Tuần 9"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu

Khi đổi mô hình tạo vector, tôi cần xử lý lại cả kho tài liệu để có thể so sánh từng đoạn với câu hỏi. Sau đó tôi kiểm tra xem câu trả lời tiếng Việt có sát với nguồn hay không.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Dùng Amazon Titan Text Embeddings V2 cho cả tài liệu và câu hỏi, rồi lập lại chỉ mục trên Qdrant Cloud. | 09/11/2026 | 10/11/2026 | AWS Bedrock Documentation |
| 3 | Kết nối Amazon Nova Lite và thử các giá trị `temperature`, `top_p` và `max_tokens` để điều chỉnh cách diễn đạt và độ dài câu trả lời. | 11/11/2026 | 11/11/2026 | AWS Bedrock Documentation |
| 4 | Kết hợp bộ lọc thông tin nguồn với ngưỡng điểm tương đồng để loại bớt các đoạn ít liên quan. | 12/11/2026 | 13/11/2026 | Qdrant Documentation |
| 5 | Đọc các đoạn tìm được rồi đối chiếu câu trả lời của Nova Lite với bản gốc. | 14/11/2026 | 14/11/2026 | Bộ test case nội bộ |
| 6 | Điều chỉnh cách gọi Bedrock bất đồng bộ để người dùng đỡ phải chờ. | 15/11/2026 | 15/11/2026 | GitHub Repository |

### Kết quả

Với bộ câu hỏi thử, các đoạn được chọn sát với câu hỏi hơn và câu trả lời tiếng Việt gọn hơn. Việc gọi Bedrock bất đồng bộ cũng giúp rút ngắn thời gian chờ trên giao diện.
