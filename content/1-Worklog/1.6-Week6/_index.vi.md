---
title: "Worklog Tuần 6"
date: 2026-10-05
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu

Nếu cắt theo số ký tự, một quy định có thể nằm ở hai đoạn khác nhau. Tôi thử các cách chia văn bản để mỗi đoạn vẫn đủ nghĩa khi người đọc xem riêng.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | So sánh cách chia theo độ dài cố định, chia đệ quy và chia theo ranh giới điều, khoản. | 05/10/2026 | 05/10/2026 | LangChain / LlamaIndex Docs |
| 3 | Điều chỉnh `chunk_size` và `chunk_overlap` rồi kiểm tra những câu nằm ở ranh giới hai đoạn. | 06/10/2026 | 06/10/2026 | Jupyter Notebook / Colab |
| 4 | Chọn thông tin cần lưu cho mỗi đoạn gồm tên, số hiệu, ngày ban hành, chương, điều, khoản và tên tệp gốc. | 07/10/2026 | 07/10/2026 | Tài liệu thiết kế hệ thống |
| 5 | Viết mã Python để đọc tiêu đề và tự động gắn thông tin nguồn vào từng đoạn. | 08/10/2026 | 09/10/2026 | GitHub Repository |
| 6 | Kiểm tra các đoạn cùng thông tin đi kèm trước khi tạo vector. | 10/10/2026 | 11/10/2026 | GitHub Repository |

### Kết quả

Tôi chọn cách tách theo điều và khoản để hạn chế cắt ngang câu. Khi xem một đoạn riêng lẻ, nhóm vẫn có thể lần lại đúng vị trí trong tệp gốc. Bộ dữ liệu đã sẵn sàng để nạp vào Qdrant.
