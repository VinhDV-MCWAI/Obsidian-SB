---
chu_de: review-xoa-them-rac
cap_nhat: 2026-12-02
---
# Review - Xoá, thêm và rác

## Mô tả

**Tác dụng:** khi đọc diff, kiểm thứ bị xoá đã hết dấu vết, thứ mới thêm có ở đủ nơi cần, không có rác, commit đúng phạm vi.

**Dùng khi:** mọi thay đổi ([[Review - Quy trình#Các mặt cần soi]]).

## Quy ước

- Import / biến thừa, định dạng, bí mật là việc của máy (lint, formatter, gitleaks) → không soi lại.
- Review soi tham chiếu máy không thấy: tham chiếu bằng chuỗi (route, key, tên class CSS, tên quyền, tên cấu hình), tài liệu, file chưa stage.

## Checklist

### Xoá

- [ ] Thứ bị xoá / đổi tên không còn được nhắc tới trong code, test, cấu hình, tài liệu; đã tìm bằng chuỗi trong cả repo.
- [ ] Thứ chỉ phần bị xoá dùng (helper, style, key, ảnh, thư viện) đã xoá theo.

### Thêm

- [ ] Thứ mới đã được đăng ký ở mọi nơi cần: route, quyền, migration, việc nền / lịch chạy.
- [ ] File mới đã stage.
- [ ] Tài liệu tính năng / README cập nhật theo thay đổi.

### Rác

- [ ] Không còn code bị comment bỏ, file tạm, dữ liệu thử.
- [ ] TODO có lý do và mã việc.
- [ ] Không đổi định dạng ở file không liên quan tới việc.

### Phạm vi commit

- [ ] Một commit một mục đích ([[Git - Commit#Mỗi commit]]); nhiều chủ đề → tách.
- [ ] Không có thứ trong [[Git - Commit#Không được commit]].
- [ ] Lockfile đổi khớp với thay đổi thư viện ([[Review - Hợp đồng và tương thích#Thư viện]]).

