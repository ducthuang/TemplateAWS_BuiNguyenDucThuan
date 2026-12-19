---
title: "Worklog Tuần 2"
date: 2026-09-02
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---
### Mục tiêu tuần 2:

* Nắm vững kiến trúc mạng cơ bản trên AWS (VPC, Subnet, Security Group) và quản lý định danh (IAM).
* Thực hành khởi tạo và cấu hình máy chủ ảo EC2, lưu trữ S3 làm nền tảng hạ tầng cho dự án thực tập.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc                                                                                                                                                                                                             | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Nghiên cứu dịch vụ Amazon VPC: <br>&emsp; + Thiết kế VPC, Public/Private Subnet <br>&emsp; + Internet Gateway, NAT Gateway, Route Table <br>&emsp; + Security Group & Network ACL <br>                              | 02/09/2026   | 02/09/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 3   | - Tìm hiểu quản lý phân quyền với AWS IAM: <br>&emsp; + IAM User, Group, Role và Policy <br>&emsp; + Nguyên tắc đặc quyền tối thiểu (Least Privilege) <br>                                                            | 03/09/2026   | 03/09/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 4   | - Tìm hiểu dịch vụ lưu trữ Amazon S3: <br>&emsp; + Bucket, Object, Storage Classes <br>&emsp; + Phân quyền Bucket Policy & Versioning <br>                                                                            | 04/09/2026   | 04/09/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 5   | - **Thực hành:** Lab tổng hợp mạng & máy chủ: <br>&emsp; + Khởi tạo Custom VPC và triển khai EC2 trong Subnet <br>&emsp; + Cấu hình Security Group mở các port cần thiết (SSH, HTTP/HTTPS) <br>                        | 05/09/2026   | 05/09/2026      | <https://cloudjourney.awsstudygroup.com/> |
| 6   | - **Thực hành:** Kết nối EC2 với S3 qua IAM Role <br> - Tổng kết kiến thức hạ tầng AWS tuần 2 cùng mentor <br>                                                                                                         | 06/09/2026   | 06/09/2026      | <https://cloudjourney.awsstudygroup.com/> |


### Kết quả đạt được tuần 2:

* Hiểu rõ cách thiết kế và phân tách mạng an toàn trên AWS với Amazon VPC bao gồm:
  * Custom VPC và Public/Private Subnet
  * Internet Gateway và Route Table
  * Security Group và Network ACL

* Nắm vững cơ chế phân quyền bảo mật thông qua IAM Role thay vì hard-code Access Key, tuân thủ nguyên tắc đặc quyền tối thiểu (Least Privilege).

* Tạo và cấu hình thành công Amazon S3 Bucket để sẵn sàng lưu trữ tài liệu thô cho hệ thống dự án.

* Triển khai thành công EC2 instance trên VPC tùy chỉnh và kết nối an toàn qua SSH.

* Kết nối thành công EC2 với S3 thông qua IAM Role để đọc/ghi dữ liệu mà không cần lưu thông tin xác thực trên máy chủ.