---
chu_de: git-common-cac-lop-kiem-tra
cap_nhat: 2026-12-02
---
# Git common - Các lớp kiểm tra

## Mô tả

**Tác dụng:** chia việc kiểm tra cho đúng lớp, không lặp, không bỏ sót.

**Dùng khi:** thiết kế hook, CI, luật repo; quyết định một kiểm tra nên chạy ở đâu.

## Quy ước

### Các lớp

Lớp càng sớm càng nhanh nhưng càng dễ bị bỏ qua.

| Lớp | Chạy khi | Mục đích | Bỏ qua được? | Chi tiết |
|---|---|---|---|---|
| Editor / extension | Lúc gõ | Báo lỗi sớm nhất | Có | (ngoài git) |
| Hook local | Commit, push | Chặn lỗi trước khi rời máy; nhanh, chỉ file đổi | Có (`--no-verify`, `LEFTHOOK=0`) | [[Git - Hook local]] |
| CI | Push, PR | **Nguồn sự thật**: chạy đủ, trong môi trường sạch | Không (required check) | [[Git - CI]] |
| Luật repo | Merge | Chặn push thẳng, buộc review + CI xanh | Không | [[Git - Bảo vệ nhánh và quyền]] |
| Review người + AI | Trước merge | Logic, thiết kế, rủi ro công cụ không thấy | Không | [[Git - Review và duyệt]] |

### Kiểm tra nào chạy ở đâu

- Hook là lớp phụ cho nhanh; **CI + luật repo là lớp bắt buộc**. Kiểm tra nào quan trọng thì phải có ở CI, có ở hook chỉ để báo sớm.
- Mỗi lệnh kiểm tra (lint, format, type, test, build, quét bí mật) **định nghĩa một lần** trong script của dự án (`package.json` scripts, `Makefile`, `composer.json` scripts…). Hook và CI cùng gọi script đó → không lệch nhau.
- Hook chỉ chạy trên file đã đổi, mục tiêu vài giây; CI chạy toàn bộ.

| Kiểm tra | Hook pre-commit | Hook pre-push | CI |
|---|---|---|---|
| Format, lint (file đã stage) | ✔ | | ✔ toàn bộ |
| Quét bí mật | ✔ (staged) | | ✔ toàn lịch sử PR |
| Commit message | ✔ (commit-msg) | | ✔ |
| Type check | | ✔ | ✔ |
| Test | | ✔ phần bị ảnh hưởng | ✔ toàn bộ |
| Build, migrate từ đầu | | | ✔ |
