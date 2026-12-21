---
title: "Worklog Tuần 5"
date: 2026-09-23
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu

Tài liệu của nhóm nằm trong nhiều loại tệp. Tôi cần đưa chúng về cùng một định dạng mà vẫn giữ được tiêu đề và thứ tự các điều khoản.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Phân loại văn bản pháp luật và quy định nội bộ theo định dạng PDF, Word và TXT. | 23/09/2026 | 23/09/2026 | Kho tài liệu dự án LegalAI |
| 3 | Thử `PyMuPDF`, `pdfplumber` và `python-docx`. Kiểm tra lỗi dấu tiếng Việt, ký tự lạ và phần đầu, cuối trang lặp lại. | 24/09/2026 | 24/09/2026 | Python Docs |
| 4 | Viết chương trình chuyển tài liệu sang Markdown, giữ các cấp tiêu đề của bản gốc. | 25/09/2026 | 25/09/2026 | GitHub Repository |
| 5 | Đưa cả bản gốc và bản đã xử lý lên Amazon S3 để nhóm cùng quản lý các phiên bản. | 26/09/2026 | 26/09/2026 | AWS Management Console (S3) |
| 6 | Đối chiếu nội dung từng điều khoản trong bản Markdown với tài liệu gốc để tìm chỗ thiếu hoặc sai. | 27/09/2026 | 29/09/2026 | Kho tài liệu dự án LegalAI |

### Kết quả

Bản Markdown vẫn phân biệt được chương, điều và khoản sau khi bỏ số trang, watermark và tiêu đề lặp. Nhóm có thể dùng các tiêu đề này để chia văn bản và mở lại bản gốc trên S3 khi cần kiểm tra.
