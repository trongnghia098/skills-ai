---
name: vit:memory
description: "Lưu và gợi nhớ ngữ cảnh lâu dài dạng file theo cơ chế memory native của Claude Code. Dùng khi cần nhớ thông tin người dùng, phản hồi, mục tiêu dự án, hoặc tham chiếu ngoài giữa các phiên."
user-invocable: true
when_to_use: "Invoke khi cần lưu một sự thật lâu dài hoặc gợi nhớ ngữ cảnh đã lưu."
category: utilities
keywords: [memory, ghi nhớ, ngữ cảnh, persistence, recall]
argument-hint: "[save <nội dung> | list | <câu hỏi cần gợi nhớ>]"
license: MIT
metadata:
  author: vit
  version: "1.0.0"
---

# Memory

Hệ thống memory dạng file, **theo đúng cơ chế memory native của Claude Code**. Mỗi memory là một file giữ một sự thật, có frontmatter; một file `MEMORY.md` làm index nạp đầu phiên.

## Vị trí lưu (native)

Memory lưu ở thư mục memory native của project, không phải trong `.claude/` của repo:

```
~/.claude/projects/<project-slug>/memory/
├── MEMORY.md            # index: 1 dòng/memory, nạp vào ngữ cảnh mỗi phiên
└── <slug>.md            # 1 sự thật + frontmatter
```

> `<project-slug>` là tên project đã được Claude Code mã hoá (ví dụ `C--www-claudekit`). Ghi thẳng vào thư mục này bằng công cụ Write — không cần tạo thủ công nếu nó đã tồn tại.

## Định dạng một memory

```markdown
---
name: <slug-ngắn-kebab-case>
description: <tóm tắt 1 dòng — dùng để xét liên quan khi gợi nhớ>
metadata:
  type: user | feedback | project | reference
---

<nội dung sự thật. Với feedback/project, thêm dòng **Why:** và **How to apply:**.
Liên kết memory liên quan bằng [[tên-memory]].>
```

Loại (`type`):
- `user` — người dùng là ai (vai trò, chuyên môn, sở thích).
- `feedback` — hướng dẫn cách làm việc (kèm lý do **Why**).
- `project` — công việc/mục tiêu/ràng buộc đang diễn ra; đổi ngày tương đối thành ngày tuyệt đối.
- `reference` — con trỏ tới tài nguyên ngoài (URL, dashboard, ticket).

## Lưu (save)

1. Xác định loại memory.
2. Kiểm tra đã có file nào bao phủ nội dung chưa — nếu có thì **cập nhật** file đó, đừng tạo trùng.
3. Tạo/sửa file `<slug>.md` với frontmatter đúng.
4. Thêm một dòng con trỏ vào `MEMORY.md`: `- [Tiêu đề](file.md) — móc ngắn`.
5. Liên kết memory liên quan bằng `[[tên]]`.

## Gợi nhớ (recall)

- `MEMORY.md` được nạp đầu phiên — đọc index trước.
- Khi một câu hỏi liên quan, mở file memory tương ứng để lấy chi tiết.
- Memory phản ánh trạng thái lúc ghi: nếu memory nhắc tới file/hàm/cờ, **xác minh còn tồn tại** trước khi khuyến nghị.

## Không lưu

- Thứ repo đã ghi sẵn (cấu trúc code, lịch sử git, CLAUDE.md).
- Thứ chỉ liên quan tới đúng cuộc hội thoại hiện tại.
- Bí mật/khoá/token.

Nếu được yêu cầu nhớ một thứ thuộc nhóm trên, hỏi lại điều gì là *không hiển nhiên* và lưu điều đó.
