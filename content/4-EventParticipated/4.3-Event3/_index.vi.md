---
title: "Event 3"
date: 2026-12-19
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch “AWS FCAJ & DurrowJones – The Software Factory”

### Tổng Quan Sự Kiện

- **Tên sự kiện:** AWS FCAJ & DurrowJones – *The Software Factory: Kỹ sư tương lai sẽ làm gì khi AI viết code thay bạn?*
- **Đơn vị đồng tổ chức:** DurrowJones & AWS First Cloud AI Journey (FCAJ)
- **Thời gian:** 09:00 – 12:00, Thứ Bảy, ngày 19/12/2026
- **Địa điểm:** Tầng 26, Bitexco Financial Tower, số 2 đường Hải Triều, phường Bến Nghé, Quận 1 (phường Sài Gòn), TP. Hồ Chí Minh
- **Vai trò:** Người tham dự

![Ảnh check-in tại sự kiện - Tầng 26 Bitexco Financial Tower](anhcheckin.png)

---

### Mục Đích Của Sự Kiện

- Giải mã bức tranh chuyển dịch từ *AI-assisted coding* sang *Agentic Development*, mô hình **The Software Factory** và **Dark Factory**.
- Làm rõ vai trò mới của kỹ sư phần mềm và kỹ sư dữ liệu khi các AI agents đảm nhận ngày càng nhiều khâu viết code, tái cấu trúc và kiểm thử.
- Trang bị cho sinh viên công nghệ bộ khung 3 năng lực cốt lõi gồm **Systems Thinking**, **Engineering Judgement** và **System Ownership**.
- Mang đến góc nhìn thực chiến từ các đội ngũ công nghệ tiên phong, tránh chạy theo trào lưu (hype).

---

### Danh Sách Diễn Giả

#### Speaker 1: Anurag (Anu) – CEO, DurrowJones

- Chia sẻ góc nhìn chiến lược về cách các tổ chức kỹ thuật hiện đại thiết kế lại quy trình phát triển phần mềm để xây dựng thông minh hơn (*build smarter*) và mở rộng nhanh hơn (*scale faster*) mà vẫn giữ vững độ tin cậy.

![Speaker 1 - Anurag (Anu), CEO DurrowJones](anuspeaker.png)

#### Speaker 2: Nguyễn Hoài Nhân (Nguyen Hoai Nhan) – AI Engineering Lead, DurrowJones

- Đi sâu vào khía cạnh kỹ thuật: cách điều phối AI agents, xây dựng vòng lặp kiểm chứng và thiết lập cổng kiểm soát chất lượng trong mô hình nhà máy phần mềm hiện đại.

![Speaker 2 - Nguyễn Hoài Nhân, AI Engineering Lead DurrowJones](NguyenHoaiNhanSpeaker.png)

*(Chương trình còn có sự góp mặt của diễn giả bí mật trong phần Hỏi – đáp trực tiếp).*

---

### Nội Dung Chuyên Sâu & Điểm Nhấn

#### 1. Tiến hóa hướng tới mô hình “The Software Factory”

Điểm nhấn xuyên suốt của buổi chia sẻ là AI không còn dừng lại ở vai trò công cụ gợi ý từng dòng code trong IDE, mà đang thúc đẩy ngành kỹ thuật phần mềm dịch chuyển qua 4 cấp độ:

| Cấp độ | Cách kỹ sư làm việc | Vai trò của AI | Điểm nghẽn chính |
| --- | --- | --- | --- |
| **AI-Assisted Coding** | Lập trình viên tự viết code và nhận gợi ý tại chỗ. | Gợi ý đoạn code ngắn, giải thích lỗi, tạo boilerplate. | Tốc độ gõ và rà soát của từng cá nhân. |
| **Agentic Development** | Giao tác vụ có phạm vi rõ ràng và giám sát nhiều bước. | Lập kế hoạch, sửa nhiều file, chạy lệnh terminal và test. | Chất lượng ngữ cảnh và độ rõ của đặc tả (spec). |
| **The Software Factory** | Thiết kế luồng công việc, quy tắc và cổng kiểm chứng. | Các agent được điều phối song song để triển khai, test và tạo PR. | Tự động hóa kiểm chứng và quản trị hệ thống. |
| **Dark Factory** | Tập trung vào bài toán sản phẩm, kiến trúc và ranh giới rủi ro. | Chu trình giao hàng gần như khép kín với ít can thiệp thủ công. | Độ tin cậy, observability và khả năng truy vết. |

Trong một **Software Factory** thực thụ, các AI agents, quy trình điều phối, hệ thống kiểm thử tự động và con người vận hành như một thể thống nhất. Tự động hóa mang lại tốc độ, còn các lớp kiểm chứng chặt chẽ đảm bảo chất lượng đầu ra.

#### 2. 3 năng lực vàng của kỹ sư thế hệ mới

Khi chi phí viết cú pháp code bằng tay giảm mạnh nhờ AI, giá trị cốt lõi của kỹ sư dịch chuyển mạnh sang 3 năng lực bền vững:

- **Systems Thinking (Tư duy hệ thống)**
  - Hiểu cách toàn bộ hệ thống liên kết từ đầu đến cuối: hợp đồng API, luồng dữ liệu (data lineage), thiết kế cơ sở dữ liệu, caching, mạng đám mây, độ trễ và cách lỗi lan truyền.
  - Nhận thức rõ rằng một đoạn code do AI tạo ra có thể vượt qua unit test cục bộ nhưng vẫn làm hỏng dịch vụ phía sau hoặc sai lệch dữ liệu tổng thể.
- **Engineering Judgement (Phán đoán kỹ thuật)**
  - Đánh giá sự đánh đổi kiến trúc (chi phí – độ trễ – độ chính xác, serverless – container, dịch vụ managed – tự vận hành).
  - Phát hiện sớm các trường hợp biên (edge cases), ảo giác hoặc lỗ hổng bảo mật tiềm ẩn trong mã nguồn sinh bởi AI trước khi đưa lên production.
  - Biết rõ *phần nào* nên giao cho AI agent và *phần nào* bắt buộc phải viết bằng mã xác định (deterministic code), kiểm tra kiểu dữ liệu chặt chẽ.
- **System Ownership (Làm chủ hệ thống)**
  - Chịu trách nhiệm trọn vẹn về kết quả vận hành thực tế chứ không chỉ dừng ở việc code chạy được trên máy cá nhân.
  - Làm chủ quy trình đánh giá tự động, giám sát (monitoring), ranh giới bảo mật, phương án rollback và khả năng bảo trì dài hạn.

#### 3. Góc nhìn thực chiến từ các đội ngũ tiên phong

Thay vì dừng ở dự đoán lý thuyết, diễn giả đối chiếu bài học thực tế từ **Stripe**, **Shopify**, **OpenAI** cùng các phân tích chuyên sâu từ chuyên gia tại **Anthropic** và **The Pragmatic Engineer**. Một số bài học nổi bật gồm:

- Các đội ngũ hiệu quả cao luôn kết hợp AI sinh code với **hàng rào kiểm tra tự động nghiêm ngặt** (type checking, linter, CI test và triển khai theo từng giai đoạn).
- Tốc độ phát triển sẽ phản tác dụng nếu khâu review code chỉ làm cho có; đặc tả rõ ràng và thay đổi (diff) nhỏ gọn giúp con người kiểm soát chất lượng hiệu quả hơn.
- Đầu tư vào mã nguồn sạch, tài liệu rõ ràng và hạ tầng dễ quan sát (observable) giúp nhân bội hiệu quả của AI agent hơn nhiều so với chỉ chạy theo mô hình lớn hơn.

---

### Ứng Dụng Vào Công Việc (Liên hệ dự án LegalAI)

Các tư duy từ sự kiện *The Software Factory* áp dụng trực tiếp vào dự án **LegalAI** mà tôi triển khai trên AWS:

- **Tư duy hệ thống xuyên suốt pipeline RAG**: Nhìn LegalAI không phải là một lời gọi prompt đơn lẻ trên Bedrock, mà là chuỗi mắt xích gồm lưu trữ tài liệu trên **Amazon S3**, phân đoạn theo Điều/Khoản bằng **AWS Lambda**, lập chỉ mục vector 512 chiều trên **Qdrant Cloud**, lọc metadata và tổng hợp câu trả lời với **Amazon Nova Lite**.
- **Phán đoán kỹ thuật khi chọn mô hình & tham số**: Cân bằng giữa chi phí, tốc độ và độ chính xác tiếng Việt bằng cách chọn vector **512 chiều** cho Titan Text Embeddings V2 và `temperature = 0.1` thay vì mặc định dùng cấu hình lớn gây tốn kém.
- **Làm chủ hệ thống qua kiểm chứng đầu ra**: Không tin tưởng mù quáng vào văn phong trôi chảy của LLM — bắt buộc lọc metadata theo ngày hiệu lực/phiên bản văn bản, đính kèm nguồn trích dẫn rõ ràng và từ chối an toàn khi câu hỏi nằm ngoài phạm vi tài liệu pháp lý.

---

### Trải Nghiệm & Bài Học Rút Ra

Tham gia **AWS FCAJ & DurrowJones – The Software Factory** ngay tại văn phòng AWS (tầng 26, Bitexco Financial Tower) mang lại cho tôi một khung tham chiếu rõ ràng để chuẩn bị hành trang cho ngành Khoa học Dữ liệu và Điện toán Đám mây.

- Sự đối chiếu giữa *AI-assisted coding* và *Software Factory* giúp tôi hiểu rõ vì sao nền tảng vững về kiến trúc, kiểm thử và quản trị hệ thống lại càng quan trọng hơn trong thời đại AI.
- Phần hỏi – đáp (Q&A) cởi mở và kết nối cộng đồng khẳng định rằng viết code chỉ là một phần của nghề kỹ sư; đặt đúng câu hỏi, đánh giá đúng đánh đổi và làm chủ chất lượng đầu ra mới là yếu tố tạo nên sự khác biệt bền vững.

> Tổng thể, sự kiện giúp tôi định hình lại con đường nghề nghiệp: chuyển từ người chỉ biết viết code sang người thiết kế hệ thống tin cậy, có phán đoán kỹ thuật vững vàng và làm chủ trọn vẹn chất lượng sản phẩm AI.