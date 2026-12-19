---
title: "Worklog Tuần 9"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Tích hợp chính thức **Amazon Bedrock** vào hệ thống với **Titan Embeddings V2** và **Amazon Nova Lite**.
* Cải tiến phương pháp truy hồi tài liệu nhằm nâng cao tính phù hợp của ngữ cảnh và độ chính xác của câu trả lời.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                                  | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------- |
| 2   | - Tích hợp mô hình **Amazon Titan Text Embeddings V2** qua Bedrock API để tạo vector embedding cho tài liệu và câu truy vấn <br> - Re-index toàn bộ kho dữ liệu pháp lý lên Qdrant Cloud theo không gian vector mới <br> | 09/11/2026   | 10/11/2026      | AWS Bedrock Documentation     |
| 3   | - Tích hợp mô hình **Amazon Nova Lite** làm mô hình ngôn ngữ sinh câu trả lời chính <br> - Tinh chỉnh các tham số suy luận (`temperature`, `top_p`, `max_tokens`) để câu trả lời súc tích, chuẩn xác <br> | 11/11/2026   | 11/11/2026      | AWS Bedrock Documentation     |
| 4   | - Cải tiến phương pháp truy hồi tài liệu: kết hợp lọc theo Metadata (Metadata Filtering) và tinh chỉnh ngưỡng điểm tương đồng (Score Threshold) <br>                                                        | 12/11/2026   | 13/11/2026      | Qdrant Documentation          |
| 5   | - Kiểm tra tính phù hợp của tập tài liệu được truy hồi (Context Relevance) và đối chiếu nội dung phản hồi từ Nova Lite với văn bản gốc <br>                                                                | 14/11/2026   | 14/11/2026      | Bộ test case nội bộ           |
| 6   | - Tối ưu hóa xử lý bất đồng bộ (Async) khi gọi Bedrock API để giảm thời gian chờ phản hồi trên giao diện người dùng <br>                                                                                   | 15/11/2026   | 15/11/2026      | GitHub Repository             |


### Kết quả đạt được tuần 9:

* Chuyển đổi thành công toàn bộ lõi AI sang hệ sinh thái **Amazon Bedrock** sử dụng **Titan Embeddings V2** và **Amazon Nova Lite**.

* Cải thiện rõ rệt chất lượng truy hồi văn bản và nội dung phản hồi tiếng Việt thông qua:
  * Kết hợp lọc Metadata và ngưỡng điểm tương đồng để loại bỏ tài liệu nhiễu
  * Tinh chỉnh tham số sinh văn bản giúp câu trả lời bám sát căn cứ pháp lý

* Giảm độ trễ phản hồi trên giao diện người dùng nhờ tối ưu hóa luồng gọi API bất đồng bộ tới Amazon Bedrock.