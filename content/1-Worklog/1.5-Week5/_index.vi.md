---
title: "Worklog Tuần 5"
date: 2026-09-23
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Thu thập, phân loại và chuẩn hóa kho dữ liệu văn bản pháp luật từ nhiều định dạng khác nhau.
* Xây dựng quy trình trích xuất và làm sạch dữ liệu (Data Cleaning) tự động phục vụ hệ thống RAG.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                                  | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------- |
| 2   | - Tổng hợp và phân loại nguồn tài liệu pháp lý & quy định nội bộ dưới các định dạng PDF, Word (.docx) và TXT <br>                                                                                          | 23/09/2026   | 23/09/2026      | Kho tài liệu dự án LegalAI    |
| 3   | - Nghiên cứu các thư viện trích xuất văn bản (`PyMuPDF`, `pdfplumber`, `python-docx`) <br> - Xử lý lỗi font chữ tiếng Việt, ký tự đặc biệt và header/footer thừa <br>                                      | 24/09/2026   | 24/09/2026      | Python Docs                   |
| 4   | - Viết script tự động chuyển đổi toàn bộ tài liệu thô sang định dạng Markdown chuẩn hóa để giữ nguyên cấu trúc đề mục <br>                                                                                 | 25/09/2026   | 25/09/2026      | GitHub Repository             |
| 5   | - Lưu trữ tập dữ liệu thô và dữ liệu đã làm sạch lên Amazon S3 để quản lý phiên bản tập trung cho nhóm <br>                                                                                                | 26/09/2026   | 26/09/2026      | AWS Management Console (S3)   |
| 6   | - Kiểm tra chéo chất lượng văn bản sau khi trích xuất, đảm bảo không mất mát hoặc sai lệch nội dung điều khoản quan trọng <br>                                                                             | 27/09/2026   | 29/09/2026      | Kho tài liệu dự án LegalAI    |


### Kết quả đạt được tuần 5:

* Hoàn thành bộ công cụ trích xuất và làm sạch văn bản tự động từ PDF, Word, TXT sang Markdown chuẩn hóa:
  * Giữ nguyên cấu trúc phân cấp của văn bản pháp luật (Chương, Điều, Khoản)
  * Loại bỏ triệt để dữ liệu nhiễu như số trang, watermark và tiêu đề lặp lại

* Chuẩn hóa toàn bộ kho dữ liệu pháp lý tiếng Việt và đồng bộ cả bản thô lẫn bản sạch lên **Amazon S3** phục vụ làm việc nhóm.

* Kiểm chứng tính toàn vẹn của dữ liệu sau tiền xử lý, sẵn sàng cho bước phân đoạn văn bản (Chunking) và tạo Vector Embedding tiếp theo.