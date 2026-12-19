---
title: "Bản đề xuất"
date: 2026-09-16
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# LegalAI: Nền tảng Tra cứu Thông tin Pháp lý & Nhân sự Ứng dụng RAG
## Giải pháp AWS Serverless cho bài toán Truy xuất Văn bản Pháp luật Tiếng Việt Chính xác

### 1. Tóm tắt điều hành
**LegalAI** là nền tảng trợ lý ảo thông minh hỗ trợ tra cứu thông tin pháp lý và quy định nhân sự nội bộ, được phát triển trong khuôn khổ chương trình thực tập **AWS First Cloud AI Journey**. Nhằm khắc phục hạn chế của việc tra cứu thủ công trên khối lượng lớn văn bản pháp luật tiếng Việt, hệ thống kết hợp kiến trúc **Retrieval-Augmented Generation (RAG)** với hạ tầng điện toán đám mây phi máy chủ (Serverless) trên AWS. Thông qua sự phối hợp giữa **AWS Amplify**, **Amazon API Gateway**, **AWS Lambda**, **Amazon Bedrock** (**Titan Text Embeddings V2** và **Amazon Nova Lite**) cùng **Qdrant Cloud** và **Supabase PostgreSQL**, LegalAI mang lại câu trả lời nhanh chóng, bám sát ngữ cảnh, kèm trích dẫn nguồn minh bạch với chi phí vận hành tối ưu.

### 2. Tuyên bố vấn đề
#### Vấn đề hiện tại
Nhân sự, bộ phận hành chính và pháp chế thường mất nhiều thời gian để tìm kiếm thủ công trong hàng trăm trang văn bản luật, bộ luật lao động và quy chế nội bộ (lưu trữ rời rạc dưới dạng PDF, Word, TXT) khi cần giải đáp các tình huống nghiệp vụ. Các công cụ tìm kiếm từ khóa truyền thống không hiểu được ngữ nghĩa câu hỏi, trong khi các mô hình ngôn ngữ lớn (LLM) thuần túy dễ gặp hiện tượng ảo giác thông tin (hallucination), thiếu cập nhật văn bản mới và không thể trích dẫn chính xác điều khoản gốc.

#### Giải pháp
LegalAI giải quyết bài toán trên bằng kiến trúc RAG chuẩn hóa triển khai trên nền tảng AWS:
* **Giao diện Web & Định tuyến**: Ứng dụng web triển khai trên **AWS Amplify Hosting** (tích hợp CDN **Amazon CloudFront**) và định tuyến tên miền riêng thông qua **Amazon Route 53**.
* **Xác thực & Lưu trữ dữ liệu người dùng**: Quản lý thông tin người dùng, lịch sử hội thoại và metadata trên **Supabase PostgreSQL**, kết hợp xác thực bảo mật qua **OTP Email**.
* **Điều phối RAG Serverless**: Yêu cầu hỏi đáp từ người dùng đi qua **Amazon API Gateway (REST API)** tới **AWS Lambda**. Tại đây, Lambda gọi **Amazon Bedrock (Titan Text Embeddings V2)** để tạo vector truy vấn, tìm kiếm các đoạn văn bản pháp lý liên quan nhất từ **Qdrant Cloud Vector Database**, sau đó gửi ngữ cảnh kèm câu hỏi tới **Amazon Bedrock (Nova Lite)** để tổng hợp câu trả lời có trích dẫn.
* **Bảo mật & Giám sát**: Phân quyền chặt chẽ bằng **AWS IAM** và theo dõi nhật ký hoạt động, hiệu năng thông qua **Amazon CloudWatch**.

#### Lợi ích và Hoàn vốn đầu tư (ROI)
* **Độ chính xác và tin cậy cao**: Mọi câu trả lời đều bám sát văn bản gốc và đính kèm trích dẫn cụ thể (Tên văn bản, Chương, Điều, Khoản), loại bỏ tình trạng suy diễn sai lệch.
* **Tối ưu hiệu suất làm việc**: Rút ngắn thời gian tra cứu quy định pháp lý từ hàng giờ xuống chỉ còn vài giây.
* **Chi phí vận hành tối ưu**: Kiến trúc Serverless tính phí theo lượt sử dụng thực tế (Pay-as-you-go) giúp duy trì chi phí hạ tầng ở mức rất thấp (khoảng 2,5 – 3,5 USD/tháng ở quy mô thử nghiệm và sử dụng nội bộ), không tốn chi phí duy trì máy chủ nhàn rỗi.

### 3. Kiến trúc giải pháp
Hệ thống áp dụng kiến trúc AWS Serverless hướng sự kiện (event-driven), tách biệt rõ ràng giữa tầng giao diện, tầng xác thực/lưu trữ hội thoại và tầng xử lý truy hồi AI. Luồng hoạt động tổng thể được minh họa qua sơ đồ dưới đây:

![Kiến trúc hệ thống LegalAI](/images/2-Proposal/legalai_architecture.png)

#### Các dịch vụ AWS sử dụng
* **Amazon Route 53**: Quản lý phân giải tên miền cho hệ thống (`legalai.id.vn`).
* **AWS Amplify Hosting & Amazon CloudFront**: Tự động build, triển khai giao diện web và phân phối nội dung tốc độ cao qua mạng lưới CDN kèm chứng chỉ bảo mật SSL/TLS.
* **Amazon API Gateway**: Cung cấp cổng giao tiếp `RAG REST API` an toàn kết nối giao diện web với tầng xử lý backend.
* **AWS Lambda**: Đóng vai trò điều phối trung tâm của luồng RAG — tiếp nhận câu hỏi, gọi mô hình embedding, truy vấn Qdrant Cloud và gọi mô hình sinh câu trả lời.
* **Amazon Bedrock**: Cung cấp các mô hình AI nền tảng dạng Serverless, bao gồm **Titan Text Embeddings V2** để mã hóa vector ngữ nghĩa và **Amazon Nova Lite** để sinh câu trả lời tiếng Việt nhanh, chuẩn xác.
* **AWS IAM**: Thiết lập quyền thực thi (Execution Permissions) cho Lambda theo nguyên tắc đặc quyền tối thiểu khi giao tiếp với Bedrock và CloudWatch.
* **Amazon CloudWatch**: Ghi nhận log thực thi, giám sát độ trễ API và cảnh báo lỗi hệ thống.

#### Thành phần bổ trợ bên ngoài
* **Qdrant Cloud Vector Database**: Lưu trữ vector embedding và payload metadata pháp lý phục vụ tìm kiếm tương đồng ngữ nghĩa (Cosine Similarity) tốc độ cao.
* **Supabase PostgreSQL**: Lưu trữ dữ liệu tài khoản người dùng, lịch sử phiên trò chuyện (Conversations) và thông tin đánh giá phản hồi.
* **OTP Email Service**: Gửi mã xác thực một lần (OTP) qua email phục vụ quy trình đăng ký và đăng nhập an toàn.

### 4. Triển khai kỹ thuật
#### Các giai đoạn triển khai
Dự án được triển khai theo 4 giai đoạn chính xuyên suốt 12 tuần thực tập:
1. **Phân tích yêu cầu & Thiết kế kiến trúc (Tuần 2–4)**: Khảo sát bài toán tra cứu pháp lý, đánh giá các mô hình Embedding/LLM hỗ trợ tiếng Việt và thiết kế kiến trúc AWS Serverless kết hợp Qdrant.
2. **Tiền xử lý dữ liệu & Lập chỉ mục Vector (Tuần 5–7)**: Trích xuất, làm sạch dữ liệu từ PDF, Word, TXT sang Markdown chuẩn hóa; phân đoạn văn bản theo cấu trúc Điều/Khoản kèm metadata và nạp vector vào Qdrant.
3. **Tích hợp Cloud & Tối ưu hóa RAG (Tuần 8–10)**: Chuyển đổi lõi AI sang **Amazon Bedrock** (Titan Embeddings V2 & Nova Lite), kết nối Lambda với Qdrant Cloud và API Gateway, tích hợp Amplify Hosting, Supabase PostgreSQL và hoàn thiện tính năng phản hồi/thống kê quản trị.
4. **Kiểm thử, Bảo mật & Bàn giao (Tuần 11–12)**: Kiểm thử chịu tải đồng thời, rà soát bảo mật IAM và API Keys, hoàn thiện tài liệu kỹ thuật và báo cáo nghiệm thu sản phẩm.

#### Yêu cầu kỹ thuật
* **Pipeline xử lý dữ liệu**: Ngôn ngữ Python (`PyMuPDF`, `python-docx`, `boto3`, `qdrant-client`) phục vụ làm sạch văn bản, bóc tách metadata tự động và đồng bộ vector.
* **Backend Serverless**: Môi trường thực thi AWS Lambda (Python) tối ưu cấu hình bộ nhớ và thời gian chờ cho các tác vụ gọi Bedrock API, kết nối qua API Gateway có cấu hình CORS và giới hạn lưu lượng (Throttling).
* **Frontend & Cơ sở dữ liệu**: Ứng dụng web triển khai qua quy trình CI/CD của AWS Amplify, kết nối trực tiếp với Supabase PostgreSQL để quản lý phiên hội thoại và xác thực OTP Email.

### 5. Lộ trình & Mốc triển khai
* **Tháng 1 (Tuần 1–4)**: Làm quen hạ tầng AWS cốt lõi (VPC, IAM, EC2, S3), khởi động dự án **LegalAI** và nghiên cứu chuyên sâu kiến trúc LLM/RAG.
* **Tháng 2 (Tuần 5–8)**: Làm sạch dữ liệu luật sang Markdown, xây dựng bộ phân đoạn văn bản theo Điều/Khoản kèm metadata, thiết lập Qdrant và tích hợp Amazon Bedrock.
* **Tháng 3 (Tuần 9–12)**: Vận hành chính thức Titan Embeddings V2 & Nova Lite, tích hợp hoàn chỉnh Amplify + Route 53 + API Gateway, kiểm soát chất lượng câu trả lời, kiểm thử tải và bảo vệ kết quả dự án.

### 6. Ước tính ngân sách
Chi tiết ước tính chi phí có thể tham khảo trên [AWS Pricing Calculator](https://calculator.aws/) hoặc tải [tệp ước tính ngân sách](../attachments/budget_estimation.pdf).

#### Chi phí hạ tầng dự kiến hàng tháng (Mức tải thử nghiệm & sử dụng nội bộ)
* **AWS Amplify Hosting & CloudFront**: ~0,50 USD/tháng (chi phí build, lưu trữ tĩnh và truyền tải dữ liệu).
* **Amazon Route 53**: 0,50 USD/tháng (1 Hosted Zone).
* **Amazon API Gateway (REST API)**: ~0,04 USD/tháng (~10.000 lượt gọi API).
* **AWS Lambda**: 0,00 USD/tháng (nằm trong hạn mức Free Tier: 1 triệu request và 400.000 GB-giây/tháng).
* **Amazon Bedrock (Titan Embeddings V2 & Nova Lite)**: ~1,50 – 2,50 USD/tháng (tính phí theo lượng token thực tế cho khoảng 10.000 lượt truy vấn).
* **Amazon CloudWatch**: 0,00 USD/tháng (nằm trong hạn mức Free Tier cho log và chỉ số cơ bản).
* **Qdrant Cloud & Supabase PostgreSQL**: 0,00 USD/tháng (sử dụng gói Free Tier đáp ứng tốt quy mô đồ án và thử nghiệm).

**Tổng chi phí ước tính**: **~2,54 – 3,54 USD/tháng** (~30,48 – 42,48 USD/12 tháng).

### 7. Đánh giá rủi ro
#### Ma trận rủi ro
* **Ảo giác thông tin (Hallucination) hoặc trích dẫn sai điều khoản**: Ảnh hưởng cao, xác suất trung bình.
* **Độ trễ mạng hoặc timeout khi gọi dịch vụ đám mây (Bedrock / Qdrant Cloud)**: Ảnh hưởng trung bình, xác suất thấp.
* **Phát sinh chi phí token ngoài dự kiến**: Ảnh hưởng trung bình, xác suất thấp.

#### Chiến lược giảm thiểu
* **Kiểm soát độ chính xác**: Thiết lập System Prompt chặt chẽ yêu cầu Nova Lite *chỉ* trả lời dựa trên ngữ cảnh được cung cấp, áp dụng ngưỡng lọc điểm tương đồng (Score Threshold) và đính kèm metadata trích dẫn cho mọi đoạn văn bản.
* **Tối ưu độ trễ**: Áp dụng xử lý bất đồng bộ (Async) trong Lambda, tối ưu kích thước chunk để tiết kiệm token đầu vào và cấu hình cơ chế retry kết hợp giám sát qua CloudWatch.
* **Kiểm soát ngân sách**: Thiết lập cảnh báo chi tiêu qua **AWS Budgets**, giới hạn tần suất truy cập (Rate Limiting) trên API Gateway và giới hạn số token đầu ra (`max_tokens`).

#### Kế hoạch dự phòng
* Hiển thị thông báo từ chối trả lời an toàn và hướng dẫn người dùng liên hệ trực tiếp bộ phận Pháp chế/Nhân sự khi hệ thống không tìm thấy văn bản đạt ngưỡng tin cậy hoặc khi dịch vụ API tạm gián đoạn.
* Sử dụng phân quyền IAM và cơ chế khóa lưu lượng trên API Gateway để ngắt ngay các truy cập bất thường gây tăng đột biến chi phí.

### 8. Kết quả kỳ vọng
#### Cải tiến kỹ thuật
* Thay thế hoàn toàn quy trình tìm kiếm văn bản thủ công bằng hệ thống hỏi đáp ngữ nghĩa tiếng Việt tức thì, có trích dẫn căn cứ pháp lý rõ ràng.
* Xây dựng thành công kiến trúc Serverless tự động mở rộng, không tốn công sức quản trị máy chủ vật lý khi bổ sung thêm kho văn bản mới.

#### Giá trị dài hạn
* Tạo ra khung giải pháp RAG chuẩn hóa trên nền tảng AWS, dễ dàng nhân rộng và tái sử dụng cho các bài toán tra cứu tri thức nội bộ khác của doanh nghiệp (hỗ trợ kỹ thuật IT, quy trình đào tạo nhân sự mới, chính sách tài chính) trong tương lai.