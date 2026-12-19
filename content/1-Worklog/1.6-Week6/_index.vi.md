---
title: "Worklog Tuần 6"
date: 2026-10-05
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Nghiên cứu và tối ưu chiến lược phân đoạn văn bản (Chunking) cho văn bản pháp lý có cấu trúc.
* Thiết kế cấu trúc Metadata chuẩn hóa nhằm nâng cao độ chính xác khi lọc dữ liệu và trích dẫn nguồn.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                                  | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------- |
| 2   | - Nghiên cứu các phương pháp Chunking: <br>&emsp; + Fixed-size Chunking <br>&emsp; + Recursive Character Splitting <br>&emsp; + Semantic / Structure-aware Chunking theo Điều/Khoản <br>                   | 05/10/2026   | 05/10/2026      | LangChain / LlamaIndex Docs   |
| 3   | - Thử nghiệm thông số `chunk_size` và `chunk_overlap` để đảm bảo mỗi đoạn văn bản giữ trọn vẹn ngữ cảnh pháp lý <br>                                                                                       | 06/10/2026   | 06/10/2026      | Jupyter Notebook / Colab      |
| 4   | - Thiết kế lược đồ Metadata cho từng chunk: <br>&emsp; + Tên văn bản, số hiệu, ngày ban hành <br>&emsp; + Chương, Điều, Khoản, tên file nguồn <br>                                                          | 07/10/2026   | 07/10/2026      | Tài liệu thiết kế hệ thống    |
| 5   | - Xây dựng module tự động bóc tách metadata từ tiêu đề văn bản và gắn kèm vào từng đoạn chunk <br>                                                                                                         | 08/10/2026   | 09/10/2026      | GitHub Repository             |
| 6   | - Đóng gói và kiểm tra bộ dữ liệu đã chunking kèm metadata hoàn chỉnh, sẵn sàng cho bước tạo Vector Embedding <br>                                                                                         | 10/10/2026   | 11/10/2026      | GitHub Repository             |


### Kết quả đạt được tuần 6:

* Xây dựng thành công bộ chia đoạn (Chunker) thông minh dựa trên cấu trúc văn bản pháp luật thay vì cắt cơ học gây đứt gãy ngữ nghĩa:
  * Giữ trọn vẹn nội dung quy định của từng điều khoản trong mỗi đoạn văn bản
  * Khắc phục tình trạng cắt ngang câu hoặc làm mất ngữ cảnh tham chiếu

* Thiết kế và triển khai module tự động gắn đầy đủ Metadata chuẩn xác (Số hiệu văn bản, Chương, Điều, Khoản) phục vụ tính năng hiển thị trích dẫn nguồn minh bạch.

* Đóng gói và kiểm chứng toàn bộ tập dữ liệu đã phân đoạn kèm metadata, sẵn sàng cho quy trình tạo Vector Embedding và nạp vào Qdrant.