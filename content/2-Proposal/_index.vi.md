---
title: "Bản đề xuất"
date: 2026-09-16
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# LegalAI – Tra cứu văn bản pháp luật và quy định nhân sự

### 1. Ý tưởng dự án

Khi nhân viên hỏi “Tôi cần gửi đơn nghỉ phép ở đâu?”, câu trả lời hữu ích nhất là chỉ rõ nơi nộp đơn và dẫn đến quy định tương ứng. Đó là cách nhóm tôi muốn **LegalAI** hỗ trợ người dùng trong dự án thực tập **AWS First Cloud AI Journey**.

Người dùng đặt câu hỏi bằng tiếng Việt. LegalAI tìm đoạn văn bản liên quan rồi dùng đoạn đó để soạn câu trả lời. Cách kết hợp tìm kiếm và tạo câu trả lời này gọi là **Retrieval-Augmented Generation (RAG)**.

### 2. Vì sao cần LegalAI?

Văn bản pháp luật và quy định nội bộ thường nằm rải rác trong các tệp PDF, Word và TXT. Người hỏi có thể dùng cụm từ “xin nghỉ” trong khi tài liệu ghi “đề nghị nghỉ phép”. Nếu chỉ tìm theo đúng từ khóa, người đọc dễ bỏ sót đoạn cần xem.

Nhóm đề xuất tìm theo nghĩa của câu hỏi. Bên dưới câu trả lời, người dùng có thể xem tên văn bản, chương, điều và khoản để kiểm tra nội dung. Nếu tài liệu chưa đủ căn cứ, ứng dụng sẽ báo rõ để người dùng hỏi lại bộ phận nhân sự hoặc pháp chế.

### 3. Kiến trúc hệ thống

![Kiến trúc hệ thống LegalAI](sodokientruclegalai.png)

#### Từ lúc mở trang đến khi nhận câu trả lời

1. Người dùng truy cập `legalai.id.vn`. **Amazon Route 53** quản lý tên miền. **AWS Amplify Hosting** triển khai giao diện và **Amazon CloudFront** phân phối nội dung qua HTTPS.
2. Người dùng đăng nhập bằng mã dùng một lần (OTP) gửi qua email. **Supabase PostgreSQL** lưu thông tin tài khoản, lịch sử hội thoại và đánh giá.
3. **Amazon API Gateway** nhận câu hỏi qua REST API và chuyển đến **AWS Lambda**. Lambda gọi **Titan Text Embeddings V2** trên **Amazon Bedrock** để chuyển câu hỏi thành vector.
4. **Qdrant Cloud** so sánh vector của câu hỏi với vector của từng đoạn tài liệu theo độ tương đồng cosine. Kết quả trả về gồm các đoạn gần nghĩa và thông tin nguồn.
5. Lambda gửi câu hỏi và các đoạn đã chọn cho **Amazon Nova Lite** trên Bedrock. Giao diện hiển thị câu trả lời kèm nguồn để người đọc đối chiếu.

Nhóm dùng **AWS IAM** để giới hạn quyền của Lambda theo từng tác vụ. Khi ứng dụng phản hồi chậm hoặc gặp lỗi, nhóm xem nhật ký và thời gian xử lý trên **Amazon CloudWatch**.

### 4. Cách triển khai

#### Chuẩn bị tài liệu

Nhóm dùng Python với `PyMuPDF` và `python-docx` để đọc PDF và Word, sau đó chuyển nội dung cùng các tệp TXT sang Markdown. Chương trình bỏ phần đầu trang lặp lại, tách văn bản theo điều, khoản và giữ thông tin nguồn cho mỗi đoạn.

Nhóm gọi Titan qua `boto3` để tạo vector, sau đó dùng `qdrant-client` để ghi dữ liệu vào Qdrant Cloud. Khi một quy định thay đổi, nhóm có thể cập nhật các đoạn liên quan và lập lại chỉ mục.

#### Kết nối ứng dụng

Phần xử lý trên Lambda dùng Python. Nhóm điều chỉnh bộ nhớ và thời gian chờ theo thời gian gọi Bedrock, sau đó cấu hình CORS và giới hạn tần suất yêu cầu trên API Gateway. Amplify tự động triển khai giao diện khi nhóm cập nhật mã nguồn.

Sau mỗi câu trả lời, người dùng có thể đánh giá và gửi góp ý. Trang quản trị tổng hợp số lượt hỏi, tỷ lệ hài lòng và những tài liệu được tra cứu nhiều để nhóm chọn nội dung cần kiểm tra lại.

### 5. Kế hoạch 12 tuần

| Thời gian | Công việc chính | Kết quả dự kiến |
|---|---|---|
| Tuần 1–4 | Thực hành VPC, IAM, EC2 và S3. Xác định nhu cầu tra cứu và so sánh các mô hình hỗ trợ tiếng Việt. | Sơ đồ hệ thống và bộ tài liệu mẫu |
| Tuần 5–7 | Làm sạch tài liệu, chia theo điều khoản và lập chỉ mục trên Qdrant. | Bản thử nghiệm tìm nguồn và trả lời câu hỏi |
| Tuần 8–10 | Tích hợp Bedrock, Lambda, API Gateway, Amplify và Supabase. Kiểm tra trích dẫn và luồng phản hồi. | Ứng dụng web có đăng nhập, hỏi đáp và đánh giá |
| Tuần 11–12 | Thử tải đồng thời, rà soát quyền truy cập và chuẩn bị buổi trình diễn. | Mã nguồn, hướng dẫn vận hành và tài liệu bàn giao |

### 6. Dự toán chi phí

Với khoảng **10.000 lượt hỏi mỗi tháng**, nhóm ước tính chi phí thử nghiệm là **2,54–3,54 USD/tháng**, tương đương **30,48–42,48 USD/năm** nếu mức sử dụng không đổi.

| Dịch vụ | Chi phí dự kiến mỗi tháng (USD) | Cơ sở ước tính |
|---|---:|---|
| AWS Amplify Hosting và CloudFront | 0,50 | Triển khai, lưu trữ và truyền dữ liệu |
| Amazon Route 53 | 0,50 | Một hosted zone |
| Amazon API Gateway | 0,04 | Khoảng 10.000 yêu cầu REST API |
| AWS Lambda | 0,00 | Giả định số lần gọi và thời gian chạy nằm trong hạn mức miễn phí |
| Amazon Bedrock | 1,50–2,50 | Lượng văn bản Titan và Nova Lite xử lý |
| Amazon CloudWatch | 0,00 | Giả định nhật ký và chỉ số nằm trong hạn mức miễn phí |
| Qdrant Cloud và Supabase PostgreSQL | 0,00 | Giả định dùng gói miễn phí cho bản thử nghiệm |

Chi phí thực tế phụ thuộc vào số lượt hỏi, độ dài tài liệu gửi cho mô hình và hạn mức còn lại của từng dịch vụ. Nhóm có thể điều chỉnh các giả định trên [AWS Pricing Calculator](https://calculator.aws/).

### 7. Rủi ro và cách xử lý

| Rủi ro | Khả năng xảy ra | Mức ảnh hưởng | Cách xử lý |
|---|---|---|---|
| Trả lời sai hoặc trích nhầm điều khoản | Trung bình | Cao | Lọc theo điểm tương đồng, yêu cầu Nova Lite chỉ dùng các đoạn đã tìm được và hiển thị nguồn. Khi thiếu căn cứ, hướng người dùng tới nhân sự hoặc pháp chế. |
| Bedrock hoặc Qdrant phản hồi chậm | Thấp | Trung bình | Giới hạn độ dài đoạn, gọi bất đồng bộ và đặt thời gian chờ. Nếu thử lại vẫn thất bại, báo cho người dùng và kiểm tra cảnh báo CloudWatch. |
| Chi phí tăng bất thường | Thấp | Trung bình | Đặt cảnh báo AWS Budgets, giới hạn độ dài câu trả lời bằng `max_tokens` và số yêu cầu qua API Gateway. Khi cần, tạm ngừng quyền gọi dịch vụ bằng IAM. |

### 8. Kết quả mong đợi

Nhóm sẽ kiểm tra liệu người dùng có tìm được đúng điều khoản khi diễn đạt câu hỏi theo nhiều cách khác nhau hay không. Với câu hỏi nằm ngoài kho tài liệu, tiêu chí đạt là ứng dụng báo thiếu căn cứ. Nhóm cũng sẽ theo dõi thời gian chờ khi nhiều người cùng truy cập.

Nếu cách làm này phù hợp, nhóm có thể dùng lại quy trình xử lý tài liệu cho hướng dẫn nhân viên mới, hỗ trợ kỹ thuật và quy định tài chính nội bộ.
