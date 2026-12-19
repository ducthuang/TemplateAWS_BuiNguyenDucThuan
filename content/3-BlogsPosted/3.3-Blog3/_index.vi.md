---
title: "Blog 3"
date: 2026-11-12
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# XÂY DỰNG HỆ THỐNG RAG VỚI AMAZON TITAN EMBEDDINGS V2 VÀ AMAZON NOVA LITE TRÊN AWS

Khi xây dựng chatbot hỗ trợ tra cứu văn bản pháp luật, một vấn đề mà nhóm mình gặp phải là làm thế nào để mô hình AI trả lời dựa trên những tài liệu đã cung cấp và có thể trích dẫn nguồn để người dùng kiểm chứng.

Chẳng hạn, khi người dùng đặt câu hỏi bằng tiếng Việt, cách diễn đạt của họ có thể khác với từ ngữ được sử dụng trong các văn bản pháp luật. Việc tìm kiếm theo từ khóa đôi khi sẽ bỏ sót những điều khoản có nội dung liên quan. Để giải quyết vấn đề này, nhóm mình sử dụng phương pháp **RAG (Retrieval-Augmented Generation)**, kết hợp khả năng tìm kiếm dữ liệu theo ngữ nghĩa với khả năng tạo câu trả lời của mô hình ngôn ngữ lớn.

Trong kiến trúc bên dưới, hệ thống được chia thành hai quy trình chính.

### 1. Data Ingestion Pipeline – Nạp và xử lý dữ liệu

Trước khi chatbot có thể trả lời câu hỏi, các tài liệu cần được xử lý và lưu trữ dưới dạng phù hợp với việc tìm kiếm theo ngữ nghĩa. Quá trình này gồm 4 bước:

* **Bước 1**: Các tài liệu gốc như PDF, DOCX và văn bản quy định được tải lên **Amazon S3**.
* **Bước 2**: **AWS Lambda** thực hiện xử lý nội dung, chia tài liệu thành từng đoạn nhỏ (*Chunking*) và bổ sung Metadata như tên văn bản, số điều, khoản hoặc nguồn tài liệu.
* **Bước 3**: **Amazon Titan Text Embeddings V2** thông qua Amazon Bedrock chuyển từng đoạn văn bản thành vector `512` chiều.
* **Bước 4**: Các vector được lưu vào cơ sở dữ liệu vector **Qdrant** cùng với nội dung và Metadata tương ứng.

Việc chia nhỏ tài liệu giúp hệ thống tìm kiếm những đoạn nội dung liên quan trực tiếp đến câu hỏi, hạn chế việc phải đưa toàn bộ văn bản vào mô hình AI trong mỗi lần truy vấn.

### 2. Query & Generation Pipeline – Truy vấn và tạo câu trả lời

Sau khi dữ liệu đã được xử lý và lưu trữ, hệ thống có thể tiếp nhận câu hỏi từ người dùng qua 5 bước:

* **Bước 5**: Người dùng gửi câu hỏi bằng tiếng Việt đến Backend API được xây dựng bằng **FastAPI** và triển khai trên **AWS Lambda**.
* **Bước 6**: **Amazon Titan Text Embeddings V2** chuyển câu hỏi thành vector `512` chiều, tương tự như quá trình xử lý tài liệu ban đầu.
* **Bước 7**: Hệ thống thực hiện tìm kiếm trên **Qdrant** bằng cách kết hợp **Metadata Filter** và **Cosine Similarity** để lựa chọn những đoạn văn bản có nội dung gần với câu hỏi.
* **Bước 8**: Backend tổng hợp câu hỏi cùng các đoạn tài liệu có độ tương đồng cao nhất (*Top-K Context*), sau đó gửi đến **Amazon Nova Lite** thông qua **Converse API** của Amazon Bedrock.
* **Bước 9**: Hệ thống trả kết quả về cho người dùng kèm theo trích dẫn từ tài liệu gốc.

### 3. Vai trò của Amazon Titan Embeddings V2 và Amazon Nova Lite

Trong quá trình xây dựng hệ thống, nhóm mình sử dụng hai mô hình trên Amazon Bedrock với hai nhiệm vụ khác nhau:

* **Amazon Titan Text Embeddings V2** đảm nhận việc chuyển đổi văn bản thành vector để phục vụ tìm kiếm theo ngữ nghĩa. Mô hình hỗ trợ các kích thước vector `256`, `512` và `1024` chiều; trong dự án này, nhóm lựa chọn sử dụng `512` chiều để cân đối giữa dung lượng lưu trữ và chất lượng tìm kiếm.
* **Amazon Nova Lite** đảm nhận việc đọc các đoạn tài liệu được truy xuất và tổng hợp thành câu trả lời cho người dùng. Nhóm cấu hình tham số `Temperature` ở mức `0.1` nhằm giảm tính ngẫu nhiên trong cách mô hình diễn đạt câu trả lời.

### 4. Một số lưu ý khi xây dựng hệ thống RAG

Chất lượng câu trả lời của chatbot phụ thuộc khá nhiều vào quá trình chuẩn bị và truy xuất dữ liệu. Nếu chia tài liệu thành những đoạn quá ngắn, các điều khoản có thể bị mất ngữ cảnh. Ngược lại, nếu mỗi đoạn quá dài, kết quả tìm kiếm có thể chứa nhiều nội dung không liên quan đến câu hỏi.

Đối với văn bản pháp luật, việc lưu trữ Metadata cũng cần được chú ý. Ví dụ, cùng một nội dung nhưng thuộc hai văn bản có thời điểm hiệu lực khác nhau thì hệ thống cần có cơ chế lọc phù hợp để tránh sử dụng nhầm quy định. Ngoài ra, khi tài liệu truy xuất được chưa đủ căn cứ để trả lời, chatbot cần thông báo cho người dùng biết thay vì tự suy đoán thêm thông tin.

Qua quá trình tìm hiểu kiến trúc này, mình nhận thấy việc lựa chọn mô hình AI chỉ là một phần của bài toán. Cách xử lý tài liệu, tổ chức dữ liệu trong Qdrant và lựa chọn ngữ cảnh đưa vào mô hình đều ảnh hưởng trực tiếp đến kết quả cuối cùng.

![Hệ thống RAG trên AWS với Amazon Titan Text Embeddings V2 và Amazon Nova Lite](Blog-3-RAG-Bedrock.png)

### Hình ảnh bài đăng trên cộng đồng

![Ảnh chụp bài đăng trên nhóm AWS Study Group](3.1.jpg)
![Ảnh chụp bài đăng trên nhóm AWS Study Group](3.2.jpg)
![Ảnh chụp bài đăng trên nhóm AWS Study Group](3.3.jpg)

### Link bài post 
* **FaceBook AWS Study group VN **:<https://www.facebook.com/groups/awsstudygroupfcj/posts/2368372810594344?locale=vi_VN>

### Tài liệu tham khảo

* **Amazon Bedrock**: <https://aws.amazon.com/vi/bedrock/>
* **Amazon Titan Text Embeddings V2**: <https://docs.aws.amazon.com/bedrock/latest/userguide/titan-embedding-models.html>
* **Amazon Nova Lite – Converse API**: <https://docs.aws.amazon.com/bedrock/latest/userguide/code-examples-converse.html>
* **Qdrant – Vector Search**: <https://qdrant.tech/documentation/search/search/>