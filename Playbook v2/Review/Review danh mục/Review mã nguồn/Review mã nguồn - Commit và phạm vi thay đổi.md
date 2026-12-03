---
chu_de: review-ma-nguon-commit-pham-vi-thay-doi
cap_nhat: 2026-12-03
---
# Review mã nguồn - Commit và phạm vi thay đổi

## Mô tả

**Tác dụng:** mỗi commit đúng một mục đích, đúng định dạng, chỉ chứa thứ cần cho việc đó. Nhờ vậy review dễ, quay lui an toàn. Quy định về commit nằm ở [[Git - Commit]]; file này chỉ liệt kê cách kiểm.

**Dùng khi:** trước commit; trước mở PR; review PR.

## Checklist

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Commit message đúng định dạng ([[Git - Commit#Định dạng]]) | Mọi | Tự động: commitlint ở hook `commit-msg`; CI kiểm title PR | Chắc chắn | Commit; CI | Mọi commit |
| Một commit một mục đích; nhiều chủ đề thì tách ([[Git - Commit#Mỗi commit]]) | Mọi | AI review: đọc `git diff --stat` và nội dung | Có căn cứ | Review AI | Mọi commit |
| Refactor không lẫn đổi hành vi trong cùng commit | Mọi | AI review | Có căn cứ | Review AI | Có refactor |
| Không đổi định dạng / sửa ở file không liên quan tới việc | Mọi | AI review: file trong diff khớp phạm vi việc | Có căn cứ | Review AI | Mọi commit |
| File mới đã stage; không sót file liên quan chưa stage | Mọi | Tự động: `git status --short` | Chắc chắn | Review máy | Thêm file |
| Không có thứ khác không được commit (file build, file cá nhân, file lớn ngoài LFS…) ([[Git - Commit#Không được commit]]) | Mọi | `.gitignore` + AI review | Có căn cứ | Review AI | Thêm file |

Bí mật trong commit: [[Review bảo mật - Bí mật, cấu hình và thư viện#Bí mật và dữ liệu nhạy cảm]].

## Nguồn

- [Conventional Commits](https://www.conventionalcommits.org/)
