---
title: "Worklog Tuần 4"
date: 2026-09-16
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Nghiên cứu chuyên sâu về Mô hình ngôn ngữ lớn (LLM) và kiến trúc Retrieval-Augmented Generation (RAG).
* Đánh giá khả năng ứng dụng trí tuệ nhân tạo trong bài toán tra cứu văn bản pháp lý tiếng Việt.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                                  | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------- |
| 2   | - Nghiên cứu nguyên lý hoạt động của Large Language Models (LLM) <br> - Tìm hiểu hiện tượng ảo giác (Hallucination) và giới hạn kiến thức của LLM truyền thống <br>                                        | 16/09/2026   | 16/09/2026      | Tài liệu nghiên cứu LLM & RAG |
| 3   | - Tìm hiểu kiến trúc Retrieval-Augmented Generation (RAG): <br>&emsp; + Quy trình Indexing (Load, Split, Embed, Store) <br>&emsp; + Quy trình Retrieval & Generation <br>                                    | 17/09/2026   | 17/09/2026      | Tài liệu nghiên cứu LLM & RAG |
| 4   | - Khảo sát các đặc thù của văn bản pháp luật Việt Nam (cấu trúc Chương, Điều, Khoản, Điểm; tính cập nhật và độ chính xác trích dẫn) <br>                                                                   | 18/09/2026   | 18/09/2026      | Bộ dữ liệu văn bản pháp luật  |
| 5   | - So sánh các giải pháp Vector Database (Qdrant, Chroma, FAISS, OpenSearch) <br> - Đề xuất lựa chọn Qdrant làm kho lưu trữ vector cho dự án **LegalAI** <br>                                               | 19/09/2026   | 19/09/2026      | Qdrant Documentation          |
| 6   | - Khảo sát các mô hình Embedding hỗ trợ tốt tiếng Việt <br> - Chuẩn bị và phân loại bộ dữ liệu pháp lý mẫu để phục vụ thử nghiệm <br>                                                                       | 20/09/2026   | 22/09/2026      | HuggingFace / AWS Docs        |


### Kết quả đạt được tuần 4:

* Hiểu sâu sắc cơ chế hoạt động của RAG và lý do RAG giải quyết triệt để bài toán trích dẫn chính xác nguồn luật, hạn chế ảo giác thông tin:
  * Tách biệt kiến thức nền của mô hình với kho tri thức pháp lý chuyên ngành bên ngoài
  * Sinh câu trả lời bám sát ngữ cảnh kèm căn cứ trích dẫn minh bạch

* Chốt được bộ công nghệ lõi cho phần AI/RAG của dự án **LegalAI** (Python, Qdrant Vector DB, các mô hình Embedding hỗ trợ tiếng Việt và LLM).

* Thu thập và phân loại được tập văn bản pháp lý mẫu đa định dạng làm đầu vào cho giai đoạn tiền xử lý dữ liệu.