---
title: "Nhật ký công việc"
date: 2026-08-26
weight: 1
chapter: false
pre: " <b> 1. </b> "
---

Trang nhật ký công việc (Worklog) này ghi lại toàn bộ quá trình **12 tuần thực tập** (từ ngày **26/08/2026 đến ngày 05/12/2026**) của tôi tại **Công ty TNHH Amazon Web Services Việt Nam (AWS First Cloud AI Journey)**. Trong suốt kỳ thực tập, tôi duy trì việc ghi chép chi tiết các hoạt động nghiên cứu kỹ thuật hằng ngày, quá trình thực hành hạ tầng đám mây AWS và tiến độ phát triển dự án nhóm **LegalAI** (Hệ thống tra cứu thông tin pháp lý và nhân sự nội bộ ứng dụng RAG).

Trong 3 tuần đầu tiên, tôi tập trung tìm hiểu quy trình làm việc tại AWS và nắm vững các nhóm dịch vụ đám mây cốt lõi (VPC, IAM, EC2, S3, RDS, DynamoDB, ECR/ECS) thông qua AWS Management Console và AWS CLI, sau đó tiến hành khởi động dự án nhóm. Từ Tuần 4 đến Tuần 12, tôi trực tiếp tham gia thiết kế và triển khai hoàn chỉnh luồng xử lý RAG — bao gồm tiền xử lý dữ liệu văn bản pháp luật tiếng Việt, phân đoạn văn bản theo cấu trúc Điều/Khoản, lập chỉ mục vector trên Qdrant Cloud, tích hợp **Amazon Bedrock** (**Titan Text Embeddings V2** và **Amazon Nova Lite**), kiểm soát chất lượng câu trả lời, kiểm thử chịu tải và bàn giao sản phẩm.

Dưới đây là tóm tắt nội dung công việc theo từng tuần trong suốt 12 tuần thực tập:

**Tuần 1:** [Làm quen môi trường thực tập tại AWS First Cloud AI Journey và tìm hiểu tổng quan dịch vụ AWS](1.1-week1/)

**Tuần 2:** [Nắm vững kiến trúc mạng VPC, phân quyền IAM và thực hành Lab EC2 & S3](1.2-week2/)

**Tuần 3:** [Tìm hiểu dịch vụ Database, Container trên AWS và khởi động dự án nhóm LegalAI](1.3-week3/)

**Tuần 4:** [Nghiên cứu Mô hình ngôn ngữ lớn (LLM), kiến trúc RAG và đặc thù văn bản pháp lý](1.4-week4/)

**Tuần 5:** [Thu thập, làm sạch và chuẩn hóa kho tài liệu pháp lý sang định dạng Markdown trên Amazon S3](1.5-week5/)

**Tuần 6:** [Thiết kế chiến lược phân đoạn văn bản theo Điều/Khoản và trích xuất Metadata tự động](1.6-week6/)

**Tuần 7:** [Xây dựng pipeline RAG cốt lõi với cơ sở dữ liệu vector Qdrant và Tìm kiếm ngữ nghĩa](1.7-week7/)

**Tuần 8:** [Tối ưu hóa pipeline RAG, nghiên cứu Amazon Bedrock và thiết lập kết nối Qdrant Cloud](1.8-week8/)

**Tuần 9:** [Tích hợp Amazon Bedrock (Titan Embeddings V2 & Nova Lite) và cải tiến thuật toán truy hồi](1.9-week9/)

**Tuần 10:** [Rà soát độ chính xác câu trả lời, hoàn thiện phản hồi người dùng & thống kê quản trị](1.10-week10/)

**Tuần 11:** [Kiểm thử chịu tải, rà soát bảo mật AWS và biên soạn sơ đồ kiến trúc, tài liệu kỹ thuật](1.11-week11/)

**Tuần 12:** [Hoàn thiện Proposal, Workshop, Báo cáo thực tập và nghiệm thu bàn giao sản phẩm](1.12-week12/)