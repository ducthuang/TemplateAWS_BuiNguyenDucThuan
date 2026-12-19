---
title: "Các bài blogs đã đăng"
date: 2026-11-24
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Tại đây là phần liệt kê và giới thiệu 3 bài viết kỹ thuật mà tôi đã chia sẻ lên cộng đồng [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj) trong quá trình thực tập, đúc kết từ kinh nghiệm thực tế khi xây dựng hệ thống hỏi đáp văn bản pháp lý **LegalAI** theo kiến trúc Serverless trên AWS:

### [Blog 1 - TRIỂN KHAI GIAO DIỆN WEB CHO HỆ THỐNG RAG VỚI AWS AMPLIFY HOSTING VÀ AMAZON ROUTE 53](3.1-Blog1/)
Bài viết hướng dẫn quy trình tự động hóa CI/CD giao diện web bằng **AWS Amplify Hosting**, cấu hình biến môi trường kết nối Backend (`VITE_API_URL`) và thiết lập tên miền riêng kèm chứng chỉ bảo mật SSL/TLS miễn phí thông qua **Amazon Route 53** và **Amazon CloudFront**[cite: 21, 22].

### [Blog 2 - CẤP QUYỀN CHO AWS LAMBDA GỌI AMAZON BEDROCK: HIỂU LEAST PRIVILEGE QUA MỘT ỨNG DỤNG RAG](3.2-Blog2/)
Bài viết chia sẻ cách phân quyền an toàn cho **AWS Lambda** thông qua **IAM Execution Role**, giới hạn quyền gọi mô hình xuống đúng ARN của **Titan Text Embeddings V2** và **Amazon Nova Lite** theo nguyên tắc đặc quyền tối thiểu (Least Privilege), đồng thời tách biệt quyền ghi nhật ký trên **Amazon CloudWatch Logs**[cite: 23, 24].

### [Blog 3 - XÂY DỰNG HỆ THỐNG RAG VỚI AMAZON TITAN EMBEDDINGS V2 VÀ AMAZON NOVA LITE TRÊN AWS](3.3-Blog3/)
Bài viết trình bày chi tiết kiến trúc hệ thống RAG hỗ trợ tra cứu văn bản pháp luật tiếng Việt gồm hai luồng Data Ingestion và Query & Generation — kết hợp **Amazon S3**, **AWS Lambda**, cơ sở dữ liệu vector **Qdrant**, **Amazon Titan Text Embeddings V2** (vector 512 chiều) và **Amazon Nova Lite** qua Converse API[cite: 29, 30].