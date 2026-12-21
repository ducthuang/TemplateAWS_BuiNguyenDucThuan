---
title: "Worklog Tuần 8"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu

Trong bản thử nghiệm đầu tiên, một số câu hỏi dài trả về cả những đoạn ít liên quan. Tôi xem lại bước tìm kiếm và cùng nhóm phát triển backend chuẩn bị đưa phần hỏi đáp lên AWS.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Kiểm tra thời gian phản hồi và các đoạn tìm được với câu hỏi dài, sau đó điều chỉnh mã xử lý. | 02/11/2026 | 02/11/2026 | GitHub Repository |
| 3 | Tìm hiểu cách cấp quyền truy cập mô hình và gọi Amazon Bedrock bằng `boto3`. | 03/11/2026 | 04/11/2026 | <https://docs.aws.amazon.com/bedrock/> |
| 4 | So sánh các mô hình Amazon Titan và Amazon Nova về chi phí, tốc độ và khả năng xử lý tiếng Việt. | 05/11/2026 | 05/11/2026 | AWS Bedrock Console |
| 5 | Cùng nhóm thiết lập môi trường trên AWS và cấu hình quyền IAM để ứng dụng gọi Bedrock. | 06/11/2026 | 06/11/2026 | AWS IAM & Bedrock Docs |
| 6 | Cấu hình địa chỉ cụm Qdrant Cloud và khóa API, sau đó đo thời gian truy vấn từ máy chủ. | 07/11/2026 | 08/11/2026 | Qdrant Cloud Console |

### Kết quả

Sau khi điều chỉnh, bản thử phản hồi nhanh hơn. Máy chủ trên AWS cũng đã truy vấn được Qdrant Cloud. Nhóm chọn Titan để tạo vector và Nova để viết câu trả lời cho lần tích hợp tiếp theo.
