---
title: "Blog 2"
date: 2026-11-18
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# CẤP QUYỀN CHO AWS LAMBDA GỌI AMAZON BEDROCK: HIỂU LEAST PRIVILEGE QUA MỘT ỨNG DỤNG RAG

Khi tìm hiểu cách xây dựng ứng dụng hỏi đáp bằng AWS, mình thấy Lambda thường là thành phần kết nối nhiều dịch vụ. Hàm nhận câu hỏi từ API Gateway, dùng một mô hình để tạo *embedding*, tìm dữ liệu liên quan trong cơ sở dữ liệu vector, rồi gọi mô hình ngôn ngữ trên Amazon Bedrock để tạo câu trả lời.

Để luồng này hoạt động, Lambda cần quyền truy cập Bedrock. Nhưng cấp quyền thế nào để hàm làm được việc cần làm mà không có thêm những quyền không cần thiết?

### 1. Execution Role giải quyết vấn đề Access Key

Mỗi hàm Lambda có một *execution role* trong IAM. Role này xác định Lambda được phép truy cập những tài nguyên nào khi chạy. Lambda sử dụng thông tin xác thực tạm thời từ role, nên ứng dụng không cần lưu Access Key trong mã nguồn hay biến môi trường.

Có thể hình dung role gồm hai phần cần quan tâm: **trust policy** cho phép dịch vụ Lambda sử dụng role, còn các **permission policy** quy định Lambda được thực hiện thao tác gì. Việc gắn role mới chỉ là bước đầu; chúng ta vẫn phải xem các policy bên trong đã phù hợp với ứng dụng hay chưa.

### 2. Cấp quyền Bedrock theo nhu cầu thực tế

Nguyên tắc *Least Privilege* nghĩa là bắt đầu với phạm vi quyền nhỏ nhất đủ để ứng dụng chạy. Nếu Lambda chỉ dùng **Titan Text Embeddings V2** để tạo embedding và **Nova Lite** để tạo câu trả lời, quyền gọi Bedrock nên giới hạn vào đúng hai mô hình đó, thay vì cấp `AmazonBedrockFullAccess`.

Khi xem xét quyền, mình sẽ tự hỏi:

* Lambda cần **gọi mô hình theo cách thông thường** hay cần **nhận phản hồi theo luồng**?
* Ứng dụng thực sự sử dụng **những mô hình nào**?
* Lambda gọi mô hình ở **region nào**, trực tiếp hay thông qua *inference profile*?

Các câu trả lời này giúp xác định đúng thao tác và tài nguyên cần cho phép trong IAM policy. Nếu dùng inference profile, phạm vi quyền cần được kiểm tra theo profile và các region mà request có thể được chuyển đến.

### 3. Quyền ghi log cần được xem riêng

Ngoài Bedrock, Lambda còn cần gửi nhật ký thực thi đến CloudWatch Logs. Log giúp mình biết hàm đã chạy đến đâu, lời gọi nào thất bại và thông báo lỗi là gì. Đây là một nhóm quyền riêng với quyền gọi mô hình; AWS có policy `AWSLambdaBasicExecutionRole` để đáp ứng nhu cầu ghi log cơ bản.

Sau khi cấu hình, mình sẽ chạy thử từng bước của ứng dụng và xem log. Nếu gặp `AccessDeniedException`, việc đầu tiên là kiểm tra role đang gắn với Lambda, thao tác bị từ chối, mô hình hoặc inference profile đang gọi và region sử dụng. Mở rộng toàn bộ quyền Bedrock chỉ để vượt qua một lỗi sẽ khiến mình khó biết ứng dụng thực sự cần quyền nào.

Cấp quyền tối thiểu không thay thế việc theo dõi chi phí hay giám sát hệ thống. Tuy vậy, nó giúp giới hạn những mô hình Lambda có thể gọi và khiến phạm vi truy cập của ứng dụng rõ ràng hơn — một thói quen đáng xây dựng ngay từ khi bắt đầu học AWS.

![Cấp quyền AWS Lambda gọi Amazon Bedrock theo nguyên tắc Least Privilege](blog2.png)

### Hình ảnh bài đăng trên cộng đồng

![Facebook Group Post Screenshot](2.1.jpg)
![Facebook Group Post Screenshot](2.2.jpg)

### Link bài post 
* **FaceBook AWS Study group VN **:<https://www.facebook.com/groups/awsstudygroupfcj/posts/2368151937283098?locale=vi_VN>

### Tài liệu tham khảo

* **Lambda Execution Role**: <https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html>
* **Bedrock và IAM**: <https://docs.aws.amazon.com/bedrock/latest/userguide/security_iam_service-with-iam.html>
* **Lambda và CloudWatch Logs**: <https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html>
* **Titan Text Embeddings V2**: <https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-titan-text-embeddings-v2.html>
* **Nova Lite**: <https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-lite.html>
* **Quyền IAM cho cross-Region inference**: <https://docs.aws.amazon.com/bedrock/latest/userguide/geographic-cross-region-inference.html>