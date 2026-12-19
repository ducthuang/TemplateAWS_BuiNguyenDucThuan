---
title: "Workshop"
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

## Tự xây trợ lý tra cứu tài liệu trên AWS

Bắt đầu với một thư mục trống và ba quy định giả định. Kết thúc bài, bạn sẽ có trang web cho phép người dùng đăng nhập bằng email, đặt câu hỏi và mở đoạn văn gốc ngay dưới câu trả lời. Bạn tự viết phần nạp dữ liệu, API và giao diện theo kiến trúc lấy cảm hứng từ LegalAI.

> **Câu hỏi** Tôi gửi đề nghị đổi ca trước 26 giờ thì lịch đã đổi chưa?
>
> **Câu trả lời mong đợi** Bạn đã gửi đúng hạn. Lịch chỉ thay đổi khi trưởng ca xác nhận.
>
> **Nguồn cần tìm** Sổ tay nhân viên, mục 1 về đổi ca.

## Bạn sẽ xây những gì?

- [5.1 · Thiết kế kiến trúc]({{< relref "/5-Workshop/5.1-Workshop-overview" >}})
- [5.2 · Tạo dự án từ thư mục trống]({{< relref "/5-Workshop/5.2-Prerequisites" >}})
- [5.3 · Xây kho tài liệu và bộ hỏi đáp]({{< relref "/5-Workshop/5.3-Knowledge-base" >}})
- [5.4 · Đưa trợ lý lên web]({{< relref "/5-Workshop/5.4-Deployment" >}})
- [5.5 · Kiểm thử và sửa lỗi]({{< relref "/5-Workshop/5.5-Validation" >}})
- [5.6 · Dọn dẹp tài nguyên]({{< relref "/5-Workshop/5.6-Cleanup" >}})

Mỗi trang ghi rõ đường dẫn tệp cần tạo. Hãy viết lần lượt để hiểu đầu ra của bước này được dùng ở bước sau như thế nào. Nếu muốn đối chiếu, bạn có thể tải bản hoàn chỉnh dưới đây. Bản mẫu không chứa khóa dịch vụ hay tài khoản dùng sẵn.

<a href="../../5-workshop/policy-assistant.zip" download>Tải mã mẫu hoàn chỉnh (ZIP)</a>

## Phạm vi và chi phí

Bạn có thể hoàn thành bước tách tài liệu bằng Python trên máy. Từ mục 5.3.2, bạn cần tài khoản dịch vụ và có thể phát sinh phí khi gọi mô hình, lưu dữ liệu và triển khai ứng dụng. Dùng một môi trường riêng, đặt cảnh báo ngân sách và thực hiện mục 5.6 sau buổi học.

Bản mẫu dùng chung một sổ tay cho mọi tài khoản được cấp quyền. Mỗi lượt hỏi độc lập và chỉ trích một đoạn. Hãy dùng dữ liệu giả định trong bài cho đến khi bạn xây dựng được cơ chế phân quyền tài liệu và kiểm tra chất lượng câu trả lời.
