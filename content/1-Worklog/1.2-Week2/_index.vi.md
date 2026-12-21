---
title: "Worklog Tuần 2"
date: 2026-09-02
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu

Tôi cần kết nối với máy EC2 qua SSH và cấp cho máy quyền đọc, ghi tài liệu trong một bucket S3.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Tìm hiểu cách lưu lượng đi qua subnet công khai và riêng tư, bảng định tuyến, Internet Gateway và NAT Gateway. So sánh security group với network ACL. | 02/09/2026 | 02/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | Tìm hiểu cách IAM cấp quyền cho người dùng, nhóm và vai trò. Tập giới hạn quyền theo từng công việc. | 03/09/2026 | 03/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 4 | Tạo bucket S3 để lưu tài liệu gốc. Tìm hiểu cách quản lý đối tượng, lớp lưu trữ, chính sách truy cập và phiên bản. | 04/09/2026 | 04/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 5 | Tạo VPC, đặt máy EC2 trong một subnet và cấu hình security group cho SSH, HTTP và HTTPS. | 05/09/2026 | 05/09/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | Gắn vai trò IAM cho EC2, thử đọc và ghi dữ liệu trên S3 rồi trao đổi kết quả với mentor. | 06/09/2026 | 06/09/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả

Tôi đã đăng nhập vào máy qua SSH và dùng vai trò IAM để truy cập S3 mà không phải lưu khóa truy cập trên máy. Qua bài này, tôi phân biệt rõ hơn giữa việc cho phép kết nối mạng và việc cấp quyền thao tác với dữ liệu.
