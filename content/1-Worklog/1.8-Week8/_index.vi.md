---
title: "Worklog Tuần 8"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Rà soát, cải tiến hiệu năng pipeline RAG và nghiên cứu dịch vụ **Amazon Bedrock**.
* Phối hợp với Backend cấu hình môi trường triển khai trên AWS và kiểm tra kết nối tới **Qdrant Cloud**.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                                  | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                         |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | -------------------------------------- |
| 2   | - Đánh giá các điểm hạn chế của pipeline RAG bản đầu (tốc độ phản hồi, độ nhiễu khi câu hỏi dài) và tối ưu hóa code xử lý <br>                                                                            | 02/11/2026   | 02/11/2026      | GitHub Repository                      |
| 3   | - Nghiên cứu dịch vụ **Amazon Bedrock**: <br>&emsp; + Kiến trúc Serverless Foundation Models <br>&emsp; + Cách kích hoạt quyền truy cập (Model Access) và gọi API qua thư viện `boto3` <br>               | 03/11/2026   | 04/11/2026      | <https://docs.aws.amazon.com/bedrock/> |
| 4   | - Khảo sát các mô hình nền tảng trên Amazon Bedrock phù hợp với chi phí và hiệu năng dự án (nhóm mô hình Amazon Titan và Amazon Nova) <br>                                                                 | 05/11/2026   | 05/11/2026      | AWS Bedrock Console                    |
| 5   | - Phối hợp với thành viên Backend thiết lập môi trường triển khai trên AWS, cấu hình IAM Policy cấp quyền gọi Amazon Bedrock an toàn <br>                                                                  | 06/11/2026   | 06/11/2026      | AWS IAM & Bedrock Docs                 |
| 6   | - Cấu hình kết nối từ hệ thống Backend lên **Qdrant Cloud** (quản lý API Key, Cluster URL và kiểm tra độ trễ truy vấn) <br>                                                                                | 07/11/2026   | 08/11/2026      | Qdrant Cloud Console                   |


### Kết quả đạt được tuần 8:

* Tối ưu hóa mã nguồn xử lý RAG phiên bản đầu, giảm độ trễ và chuẩn bị cấu trúc module sẵn sàng chuyển đổi sang dịch vụ AI đám mây.

* Nắm vững kiến trúc và quy trình tích hợp các mô hình AI tạo sinh trên **Amazon Bedrock** thông qua AWS SDK (`boto3`):
  * Thiết lập quyền truy cập mô hình (Model Access) và phân quyền IAM Policy an toàn
  * Lựa chọn dòng mô hình **Amazon Titan** và **Amazon Nova** đáp ứng tốt tiêu chí tốc độ, chi phí và khả năng xử lý tiếng Việt

* Kết nối thông suốt hạ tầng Backend trên AWS với **Qdrant Cloud**, sẵn sàng cho giai đoạn tích hợp chính thức ở tuần tiếp theo[cite: 1, 3].