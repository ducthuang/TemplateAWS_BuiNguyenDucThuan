---
title: "Event 1"
date: 2026-11-28
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Bài thu hoạch “AWS for Software & Technology Companies Day”

### Mục Đích Của Sự Kiện

- Chia sẻ cách thu hẹp khoảng cách khi đưa AI từ bản thử nghiệm (POC) lên môi trường vận hành thực tế (production)
- Giới thiệu kiến trúc xây dựng các sản phẩm dữ liệu tin cậy, có quản trị và sẵn sàng cho AI Agent
- Trình bày hệ sinh thái công cụ Agentic AI hỗ trợ di chuyển và hiện đại hóa hệ thống quy mô lớn trên AWS

### Danh Sách Diễn Giả

- **Hùng Gia** – Manager, Solutions Architecture AWS (Khai mạc)
- **Dũng Hà** – Solutions Architect, AWS (Phiên 1)
- **Bình Trần** – Senior Solutions Architect, AWS (Phiên 2)
- **Taiki Đặng** – Solutions Architect, Migration & Modernize | Security AWS (Phiên 3)

### Nội Dung Nổi Bật

#### Khai mạc

- Diễn giả **Hùng Gia** mở đầu chương trình và giới thiệu định hướng ứng dụng AI quy mô doanh nghiệp trên nền tảng AWS.

#### Phiên 1: From Demo to Deployment – Solving Agentic AI's Toughest Challenges

- **Vấn đề cốt lõi**: Theo khảo sát S&P Global 2025, trung bình các tổ chức hủy bỏ **46%** dự án thử nghiệm AI (POC) trước khi đưa vào vận hành thực tế do vướng phải *"khoảng cách từ nguyên mẫu đến sản xuất"* (prototype-to-production chasm).
- **4 trụ cột đưa AI Agent lên Production**:
  - **Operational Excellence (Vận hành xuất sắc)**: Giám sát toàn diện (Observability – *"không thể sửa thứ bạn không nhìn thấy"*), tối ưu đánh đổi giữa chi phí, độ trễ và độ chính xác thông qua danh mục suy luận của **Amazon Bedrock**.
  - **Data & Context (Dữ liệu & Ngữ cảnh)**: Phần lớn lỗi của Agent xuất phát từ dữ liệu chứ không phải mô hình. Cần đầu tư vào chiến lược phân mảnh (chunking), xếp hạng truy xuất (relevance ranking), chất lượng embedding, độ tươi mới của chỉ mục (freshness) và quản lý bộ nhớ ngắn hạn/dài hạn qua **AgentCore Memory**.
  - **Reliability (Độ tin cậy)**: Dùng mã xác định (deterministic code) cho các tác vụ tính toán và kiểm tra quy tắc thay vì giao hoàn toàn cho Agent; kết hợp đánh giá chất lượng liên tục qua **AgentCore Evaluations** (13 bộ đánh giá tích hợp sẵn và bộ đánh giá tùy chỉnh), kiểm thử A/B và tự động rollback khi giảm chất lượng.
  - **Trust (Niềm tin & Bảo mật)**: Xác thực danh tính (Identity), cô lập phiên làm việc (Session Isolation), áp đặt chính sách trước khi thực thi và thiết lập hàng rào bảo vệ với **Amazon Bedrock Guardrails** để chặn các câu hỏi ngoài phạm vi (ví dụ: từ chối tiết lộ lương nội bộ).

#### Phiên 2: Building High-Quality Data Products for AI Agents

- **Thông điệp trọng tâm**: Con người có khả năng tự suy luận ngầm và dừng lại khi thấy số liệu bất thường, nhưng AI Agent sẽ hành động ngay lập tức và *"thất bại một cách tự tin"* nếu thiếu dữ liệu chuẩn.
- **5 thuộc tính dữ liệu sẵn sàng cho AI**: Trusted (Tin cậy), Contextual (Có ngữ cảnh), Traceable (Truy xuất nguồn gốc), Governed (Được quản trị), Operational (Có thể hành động).
- **4 khối kiến trúc cần xây dựng theo đúng thứ tự**:
  - **Data Contracts & Quality (Hợp đồng dữ liệu & Chất lượng)**: Chặn sai sót ngay tại nguồn phát sinh bằng **Managed Service for Apache Flink**, **AWS Glue Data Quality** và **Amazon SageMaker Catalog** để tránh một số liệu sai làm hỏng toàn bộ các lớp phía trên.
  - **Traceability & Governance (Truy xuất & Quản trị)**: Ghi lại toàn bộ chuỗi quyết định (ai yêu cầu, dùng phiên bản dữ liệu nào, nguồn gốc dữ liệu từ đâu, Agent đã gọi công cụ gì) qua **AgentCore Observability**, **AWS CloudTrail** và **OpenLineage**. Giới hạn quyền theo nguyên tắc *Act-on-Behalf* (hành động thay mặt người dùng) kết hợp kiểm soát truy cập chi tiết bằng ngôn ngữ chính sách **Cedar** và **AWS Lake Formation**.
  - **The Context Layer (Lớp ngữ cảnh)**: Định nghĩa thống nhất thuật ngữ kinh doanh (Business Glossary), công thức chỉ số (Metrics as code với `dbt`), quan hệ thực thể (Ontology / GraphRAG với **Amazon Neptune**) và dữ liệu mẫu chuẩn xác (Ground-truth SQL).
  - **From Searchable to Actionable (Từ tìm kiếm đến hành động)**: Sử dụng định dạng bảng mở **Apache Iceberg** trên **Amazon S3 Tables** để Athena, Redshift và Spark truy cập chung một bản dữ liệu; kết nối Agent qua giao thức mở **MCP** và **A2A** trên **AgentCore Gateway**. Khi cho phép Agent ghi dữ liệu ngược lại hệ thống (Write-back), bắt buộc phải có 5 hàng rào: công cụ hẹp (typed inputs), giới hạn cứng bằng Cedar, phê duyệt con người với tác động lớn, khóa chống trùng lặp (idempotency keys) và ghi vết đầy đủ.

#### Phiên 3: Migration at Scale with Agentic AI: AWS Transform and Beyond

- **Chuyển dịch mô hình di chuyển hệ thống (Migration)**: Chuyển từ mô hình truyền thống (tốc độ phụ thuộc vào số lượng nhân sự) sang **Agentic AI Migration**, nơi Agent trực tiếp đảm nhận luồng công việc và con người giữ vai trò phê duyệt quyết định.
- **Hệ sinh thái công cụ kết hợp**:
  - **AWS Transform**: Dịch vụ Agentic AI chuyên biệt cho di chuyển và hiện đại hóa quy mô lớn (đã xử lý hơn 7 tỷ dòng code, tiết kiệm ~2 triệu giờ công thủ công), gồm đánh giá TCO miễn phí (Assess), lập kế hoạch sóng di chuyển (Plan), thiết lập Landing Zone, chuyển đổi mạng/tường lửa sang IaC (Terraform/CDK/CloudFormation), Rehost lên EC2 hoặc Containerize lên ECS/EKS.
  - **Kiro (IDE / CLI)**: Giao diện hội thoại kết nối qua MCP Server, giúp kỹ sư điều khiển, kiểm tra trạng thái và phê duyệt các tác vụ của **AWS Transform** và **Cloud Migration Factory (CMF)** ngay trong môi trường lập trình.
  - **Amazon Bedrock AgentCore**: Đóng vai trò trợ lý điều phối các tác vụ vận hành xung quanh mỗi đợt chuyển đổi (tự động tạo ticket trên ServiceNow/Jira, kiểm tra sau cutover, gửi email thông báo).
- **3 mô hình triển khai thực tế**: **Assist** (giữ nền tảng Cloud Migration Factory sẵn có và dùng Kiro + AWS Transform Assessment), **Automate** (tự động hóa trọn gói bằng AWS Transform với các chốt phê duyệt Human-in-the-loop) và **Orchestrate** (kết hợp AWS Transform + Kiro + AgentCore trên ngữ cảnh dùng chung cho cả người và Agent).

### Những Gì Học Được

- Đưa AI từ bản demo lên production phụ thuộc nhiều vào giám sát, đánh giá liên tục và chất lượng dữ liệu hơn là chỉ thay đổi mô hình ngôn ngữ.
- Các bước kiểm tra quy tắc và giới hạn quyền truy cập nên giao cho mã xác định (deterministic code) và chính sách rõ ràng (**Cedar**, **Bedrock Guardrails**, IAM tối thiểu).
- Nền tảng dữ liệu cho AI cần xây từ gốc lên ngọn: hợp đồng dữ liệu và truy xuất nguồn gốc trước, lớp ngữ cảnh sau, cuối cùng mới mở quyền hành động có kiểm soát.

### Ứng Dụng Vào Công Việc

- **Cải thiện dữ liệu & ngữ cảnh cho LegalAI**: Tinh chỉnh cách chia đoạn theo Điều/Khoản, lọc metadata (ngày hiệu lực, phiên bản văn bản) và ngưỡng điểm tương đồng để tài liệu truy xuất luôn chính xác.
- **Bổ sung hàng rào bảo vệ và kiểm tra xác định**: Kết hợp **Amazon Bedrock Guardrails** với logic kiểm tra định dạng trích dẫn và chặn các câu hỏi ngoài phạm vi tài liệu pháp lý.
- **Tăng cường đánh giá và giám sát**: Duy trì bộ câu hỏi kiểm thử cố định và theo dõi độ trễ, lượng token, lỗi truy xuất trên **Amazon CloudWatch** mỗi khi cập nhật prompt hoặc mô hình.

### Trải nghiệm trong event

Tham gia sự kiện **AWS for Software & Technology Companies Day** giúp tôi nhìn rõ hơn những bài toán thực tế khi đưa hệ thống AI ra khỏi phạm vi bản demo.

#### Học hỏi từ đội ngũ Solutions Architect của AWS
- Các phần chia sẻ từ anh **Hùng Gia**, **Dũng Hà**, **Bình Trần** và **Taiki Đặng** đi thẳng vào các vướng mắc thực tế như lý do 46% dự án POC bị dừng trước khi lên production.

#### Liên hệ trực tiếp với dự án LegalAI
- Những điểm nhấn về chunking, xếp hạng truy xuất, độ tươi mới của chỉ mục và guardrails khớp sát với các vấn đề nhóm tôi gặp phải khi làm hệ thống tra cứu văn bản pháp lý tiếng Việt trên Amazon Bedrock và Qdrant.

#### Một số hình ảnh khi tham gia sự kiện

![Hình ảnh sự kiện 1 - Thẻ Check In](theten.jpg)

![Hình ảnh sự kiện 2 - Check In cùng Lead Tech ACB ](anhchekin.jpg)

![Hình ảnh sự kiện 3 - Làm Lab  ](anhlamlab.jpg)
> Tổng thể, sự kiện giúp tôi mở rộng góc nhìn từ việc gọi API mô hình AI sang xây dựng hợp đồng dữ liệu, cơ chế đánh giá liên tục và hàng rào bảo mật để hệ thống vận hành ổn định trên AWS.