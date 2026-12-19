---
title: "Worklog Tuần 7"
date: 2026-10-19
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Xây dựng hoàn chỉnh pipeline RAG cơ bản bao gồm tạo Vector Embedding, lưu trữ vector và tìm kiếm ngữ nghĩa (Semantic Search).
* Tích hợp cơ sở dữ liệu vector **Qdrant** và thử nghiệm truy hồi ngữ cảnh cung cấp cho mô hình ngôn ngữ lớn (LLM).

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                                  | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------- |
| 2   | - Thiết lập và khởi chạy **Qdrant** Vector Database (cấu hình Collection, kích thước vector và độ đo Cosine Similarity) <br>                                                                               | 19/10/2026   | 19/10/2026      | Qdrant Documentation          |
| 3   | - Viết pipeline chuyển đổi toàn bộ các đoạn văn bản đã xử lý thành vector embedding và nạp (upsert) vào Qdrant kèm payload metadata <br>                                                                   | 20/10/2026   | 21/10/2026      | GitHub Repository             |
| 4   | - Phát triển module Tìm kiếm ngữ nghĩa (Semantic Search): chuyển câu hỏi người dùng thành vector và truy vấn Top-K tài liệu liên quan nhất <br>                                                            | 22/10/2026   | 22/10/2026      | Qdrant Python Client Docs     |
| 5   | - Xây dựng Prompt Template chuyên biệt cho lĩnh vực pháp lý, yêu cầu mô hình chỉ trả lời bám sát ngữ cảnh được cung cấp <br>                                                                               | 23/10/2026   | 24/10/2026      | Prompt Engineering Guide      |
| 6   | - Chạy thử nghiệm end-to-end luồng RAG phiên bản đầu tiên với bộ câu hỏi kiểm thử nội bộ <br>                                                                                                              | 25/10/2026   | 25/10/2026      | GitHub Repository             |


### Kết quả đạt được tuần 7:

* Hoàn thiện pipeline RAG từ khâu mã hóa, nạp dữ liệu vào **Qdrant** đến khâu truy hồi ngữ cảnh và sinh câu trả lời:
  * Cấu hình Qdrant Collection sử dụng độ đo Cosine Similarity để tối ưu hóa độ chính xác khi so khớp ngữ nghĩa
  * Lưu trữ đầy đủ payload metadata đi kèm vector để phục vụ trích dẫn điều khoản nguồn

* Thiết kế thành công bộ Prompt Template chuyên biệt cho lĩnh vực pháp lý, giúp kiểm soát chặt chẽ phạm vi trả lời của mô hình.

* Kiểm thử thành công phiên bản RAG đầu tiên với tập câu hỏi tra cứu nội bộ, hệ thống bước đầu truy xuất và trả lời đúng các quy định pháp luật liên quan.