---
title: "Worklog Tuần 4"
date: 2026-09-16
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu

Một câu trả lời nghe hợp lý vẫn có thể dẫn sai điều khoản. Tôi tìm hiểu cách kết hợp tìm kiếm tài liệu với mô hình ngôn ngữ để người đọc có thể kiểm tra từng câu trả lời.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Tìm hiểu vì sao mô hình ngôn ngữ lớn (LLM) đôi khi trả lời sai hoặc dùng thông tin cũ. | 16/09/2026 | 16/09/2026 | Tài liệu nghiên cứu LLM & RAG |
| 3 | Tìm hiểu hai bước trong quy trình RAG (Retrieval-Augmented Generation). Phần đầu đọc, chia và lập chỉ mục văn bản. Phần sau tìm đoạn liên quan để mô hình trả lời. | 17/09/2026 | 17/09/2026 | Tài liệu nghiên cứu LLM & RAG |
| 4 | Xem cách văn bản pháp luật Việt Nam đánh số chương, điều, khoản, điểm và cách nhận biết phiên bản cần trích dẫn. | 18/09/2026 | 18/09/2026 | Bộ dữ liệu văn bản pháp luật |
| 5 | So sánh Qdrant, Chroma, FAISS và OpenSearch rồi đề xuất dùng Qdrant cho LegalAI. | 19/09/2026 | 19/09/2026 | Qdrant Documentation |
| 6 | Khảo sát các mô hình tạo vector cho tiếng Việt và phân loại tài liệu mẫu theo định dạng. | 20/09/2026 | 22/09/2026 | HuggingFace / AWS Docs |

### Kết quả

Nhóm chọn Python và Qdrant cho bản thử nghiệm. Khi chuẩn bị tài liệu mẫu, tôi nhận ra cần giữ cả số điều và khoản đi kèm mỗi đoạn. Nhờ vậy, người đọc có thể mở đúng phần cần đối chiếu dù mô hình diễn đạt lại nội dung.
