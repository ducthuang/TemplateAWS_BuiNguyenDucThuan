---
title: "Viết và tách sổ tay mẫu"
weight: 1
chapter: false
pre: " <b> 5.3.1. </b> "
aliases: ["/5-workshop/5.3-s3-vpc/5.3.1-create-gwe/"]
---

## Tạo dữ liệu đầu tiên

Mỗi dòng bắt đầu bằng `## ` mở một quy định mới. Giữ điều kiện và ngoại lệ cùng với nội dung chính. Ví dụ, thời hạn 24 giờ và yêu cầu trưởng ca xác nhận phải nằm trong cùng một đoạn. Đây là nội quy hư cấu để thử phần mềm.

**`api/handbook.md`**

```markdown
## 1. Đổi ca / Shift swaps
Gửi đề nghị cho trưởng ca trước giờ bắt đầu ít nhất 24 giờ.
Lịch chỉ thay đổi khi trưởng ca xác nhận.
Send the request to the shift supervisor at least 24 hours before
the shift starts. The schedule changes only after confirmation.

## 2. Nghỉ phép / Leave
Gửi đơn nghỉ phép cho phòng Nhân sự qua cổng nội bộ.
Submit leave requests to Human Resources via the staff portal.

## 3. Mất thẻ / Lost badges
Báo ngay cho bộ phận An ninh nếu mất thẻ nhân viên.
Report a lost staff badge to Security immediately.
```

## Viết hàm tách theo tiêu đề

Hàm đọc tệp cạnh mã Python, tạo một bản ghi khi gặp tiêu đề và nối những dòng tiếp theo vào phần nội dung. Trường `file` và `title` cho biết phải mở tài liệu nào và tìm mục nào. Nếu một tiêu đề không có nội dung, chương trình dừng để bạn sửa trước khi tính phí tạo vector.

**`api/chunks.py`**

```python
from pathlib import Path


def read_sections():
    source = Path(__file__).with_name("handbook.md")
    sections = []
    for line in source.read_text(encoding="utf-8-sig").splitlines():
        if line.startswith("## "):
            sections.append({"title": line[3:].strip(),
                             "file": source.name, "text": ""})
        elif line.strip():
            if not sections:
                raise ValueError("Start with a ## heading")
            item = sections[-1]
            item["text"] = (item["text"] + " " + line.strip()).strip()
    if not sections or any(not s["title"] or not s["text"] for s in sections):
        raise ValueError("Missing heading or text")
    return sections


if __name__ == "__main__":
    for item in read_sections():
        print(item["title"], len(item["text"]))
```

```powershell
& $py -X utf8 api\chunks.py
```

**Kết quả cần thấy** là ba dòng theo thứ tự đổi ca, nghỉ phép và mất thẻ, kèm số ký tự của từng đoạn. Thử thêm một tiêu đề rỗng ở cuối tệp và chạy lại. Khi thấy lỗi `Missing heading or text`, xóa tiêu đề rỗng rồi kiểm tra lại. Bước này chưa kết nối mạng.

**Tiếp theo** · [5.3.2 · Lập chỉ mục và sinh câu trả lời]({{< relref "/5-Workshop/5.3-Knowledge-base/5.3.2-Vector-index" >}})
