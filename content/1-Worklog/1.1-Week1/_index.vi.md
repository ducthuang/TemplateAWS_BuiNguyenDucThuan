---
title: "Worklog Tuần 1"
date: 2026-08-26
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu

Trong tuần đầu tại First Cloud AI Journey (FCAJ), tôi muốn tự tạo một máy chủ trên AWS và kiểm tra trạng thái máy bằng cả giao diện web lẫn dòng lệnh.

### Công việc trong tuần

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 4 | Gặp các thành viên FCAJ và đọc nội quy thực tập. | 26/08/2026 | 26/08/2026 |  |
| 5 | Tìm hiểu bốn nhóm dịch vụ AWS về tính toán, lưu trữ, mạng và cơ sở dữ liệu. | 27/08/2026 | 27/08/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 6 | Tạo tài khoản AWS Free Tier, làm quen với AWS Management Console và cài đặt AWS CLI. | 28/08/2026 | 28/08/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 2 | Tìm hiểu cách chọn loại máy EC2, ảnh máy ảo (AMI) và ổ đĩa EBS. Xem cách dùng SSH và Elastic IP. | 31/08/2026 | 31/08/2026 | <https://cloudjourney.awsstudygroup.com/> |
| 3 | Khởi tạo máy EC2, kết nối qua SSH và gắn thêm ổ đĩa EBS. | 01/09/2026 | 01/09/2026 | <https://cloudjourney.awsstudygroup.com/> |

### Kết quả

Tôi đã kết nối được với máy EC2 qua SSH. Để làm quen với hai cách quản lý tài nguyên, tôi đối chiếu thông tin trên AWS Management Console với kết quả trả về từ AWS CLI.

![Tài khoản AWS Free Tier](accfree.jpg)

![Giao diện AWS Management Console](console.jpg)

Sau khi đặt vùng mặc định, tôi dùng AWS CLI để kiểm tra tài khoản, liệt kê các vùng, xem máy EC2 đang chạy và quản lý cặp khóa.

![Cấu hình AWS CLI trên máy](caidatvacauhinh.jpg)

![Kết quả kiểm tra dịch vụ bằng AWS CLI](dichvu.jpg)

**Cùng một tài nguyên trên hai giao diện**

![Tài nguyên trên AWS Management Console](dongboweb.jpg)

![Tài nguyên tương ứng trong AWS CLI](dongbocmd.jpg)
