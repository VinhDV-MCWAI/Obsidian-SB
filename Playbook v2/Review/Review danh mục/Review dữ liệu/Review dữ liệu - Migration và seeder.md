---
chu_de: review-du-lieu-migration-seeder
cap_nhat: 2026-12-03
---
# Review dữ liệu - Migration và seeder

## Mô tả

**Tác dụng:** thay đổi cấu trúc DB chạy được trên dữ liệu thật, không khoá bảng lâu, quay lui được, và không làm gãy bản code đang chạy lúc triển khai. Dữ liệu mẫu / dữ liệu ban đầu (seed) đúng và chạy lại an toàn.

**Dùng khi:** thay đổi chạm tới migration, model / entity, cấu trúc bảng, kiểu cột, index, ràng buộc, seed. Tốc độ truy vấn (N+1, index cho truy vấn): [[Review hiệu năng - Truy vấn, xử lý và chịu tải]].

## Quy ước

- Máy (CI) chỉ chạy migrate trên DB trống. Migration chạm bảng đã có dữ liệu → chạy thử cả migrate và quay lui trên bản sao dữ liệu giống thật, ghi kết quả vào báo cáo review.
- Lúc triển khai, code cũ và cấu trúc mới chạy cùng lúc. Đổi cấu trúc mà code đang chạy còn dùng → **làm theo hai bước** (expand / contract):
  - Lần triển khai đầu thêm cái mới; code dùng được cả cũ lẫn mới.
  - Lần sau, khi không còn code nào dùng cái cũ, mới bỏ cái cũ.
- Migration đổi cấu trúc và migration biến đổi dữ liệu để riêng. Migration biến đổi dữ liệu chạy lại được mà không hỏng (idempotent).

## Checklist

### Migration chạy được

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Migrate từ DB trống rồi seed chạy được | DB | Tự động: CI chạy migrate + seed | Chắc chắn | CI | Migration, seed |
| Quay lui chạy được: migrate → rollback → migrate lại không lỗi | DB | Tự động: CI chạy ba lệnh liên tiếp trên DB trống | Chắc chắn (trên DB trống) | CI | Migration |
| Đổi model / entity có migration đi kèm; không thiếu migration | DB | Tự động khi framework có lệnh: `makemigrations --check` (Django), `prisma migrate diff` (Prisma) | Chắc chắn khi có công cụ; không thì Có căn cứ | CI | Model, entity |
| Không sửa migration đã chạy ở môi trường khác; thay đổi tiếp theo là migration mới | DB | Tự động: script CI báo lỗi khi file migration đã có ở nhánh chính bị sửa | Chắc chắn | CI | File migration cũ |
| Migration chạm bảng có dữ liệu đã chạy thử migrate + quay lui trên bản sao giống thật; kết quả ghi trong báo cáo | DB | Kiểm thử thủ công trên bản sao | Cần người | Review PR | Bảng đã có dữ liệu |

### An toàn với dữ liệu thật

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Quay lui không làm mất dữ liệu ngoài ý muốn (rollback xoá cột vừa được ghi dữ liệu) | DB | AI review | Có căn cứ | Review AI | Migration |
| Thêm cột bắt buộc vào bảng có dữ liệu → có giá trị mặc định hoặc bước điền dữ liệu | DB | Công cụ hỗ trợ: linter migration (squawk cho PostgreSQL, strong_migrations cho Rails); AI review | Cần xem cảnh báo | CI; Review AI | Thêm cột |
| Thêm ràng buộc duy nhất / không rỗng / khoá ngoại → dữ liệu đang có đã thoả, hoặc có bước dọn trước | DB | AI review; truy vấn đếm dòng vi phạm trên bản sao | Có căn cứ | Review AI | Thêm ràng buộc |
| Đổi tên / xoá / đổi kiểu cột, bảng theo hai bước; bước xoá chỉ làm khi code đang chạy không còn dùng | DB, API | Công cụ hỗ trợ: linter migration; AI review tìm nơi dùng | Cần xem cảnh báo | CI; Review AI | Đổi tên, xoá, đổi kiểu |
| Bảng lớn không bị khoá lâu: tạo index không khoá (`CREATE INDEX CONCURRENTLY` của PostgreSQL), thêm ràng buộc `NOT VALID` rồi `VALIDATE`, cập nhật dữ liệu chia lô; đặt `lock_timeout` | DB | Công cụ hỗ trợ: linter migration; AI review | Cần xem cảnh báo | CI; Review AI | Index, ràng buộc, cập nhật dữ liệu bảng lớn |
| Migration xoá / biến đổi dữ liệu không đảo ngược được → ghi rõ trong PR, có bản sao lưu trước khi chạy | DB | Review thủ công | Cần người | Review PR | Xoá cột / bảng, biến đổi dữ liệu |

### Kiểu cột

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Kiểu cột đúng dữ liệu: tiền dùng số thập phân cố định (`decimal`), thời điểm lưu kèm múi giờ hoặc quy ước UTC, độ dài chuỗi đủ cho dữ liệu thật | DB | AI review | Có căn cứ | Review AI | Cột mới, đổi kiểu |
| Bảng / cột chứa chữ dùng bộ mã đủ Unicode (MySQL: `utf8mb4`, không `utf8`) và collation đúng cho so sánh / sắp xếp | DB | AI review | Có căn cứ | Review AI | Bảng mới, cột chữ |
| Cột cho phép rỗng hay không khớp với kiểu khai báo trong code | DB, API | AI review | Có căn cứ | Review AI | Cột mới, đổi rỗng / không rỗng |

### Seeder

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Seed khớp cấu trúc mới, chạy được | DB | Tự động: CI chạy migrate + seed | Chắc chắn | CI | Seed, migration |
| Seed dữ liệu danh mục (dữ liệu ban đầu cần ở mọi môi trường) chạy lại an toàn, không tạo trùng | DB | AI review; CI chạy seed hai lần | Chắc chắn khi CI chạy hai lần; không thì Có căn cứ | CI | Seed danh mục |
| Seed dữ liệu thử không chạy được ở production | DB, Hạ tầng | AI review: điều kiện môi trường | Có căn cứ | Review AI | Seed dữ liệu thử |
| Seed không chứa dữ liệu thật, dữ liệu cá nhân, mật khẩu / bí mật thật | DB | AI review; quét bí mật | Có căn cứ | Review AI | Seed |
| Dữ liệu mẫu đúng nghiệp vụ: đủ các trạng thái, vai trò, ca biên để thử luồng | DB | Review thủ công | Cần người | Review PR | Seed dữ liệu thử |

## Thiết lập

Bước CI kiểm migration chạy được và quay lui được, ví dụ Laravel (đổi lệnh theo framework):

```yaml
- run: php artisan migrate --force
- run: php artisan migrate:rollback --force
- run: php artisan migrate --force
- run: php artisan db:seed --force
- run: php artisan db:seed --force   # chạy lần hai: seed danh mục phải không tạo trùng
```

Chặn sửa migration đã có ở nhánh chính (đổi thư mục theo dự án):

```bash
git diff --name-only --diff-filter=MRD origin/main...HEAD -- database/migrations \
  | grep . && { echo "Không sửa / xoá migration đã có, hãy thêm migration mới"; exit 1; } || true
```

## Bẫy

- CI qua vì DB trống, lên production lỗi vì dữ liệu thật vi phạm ràng buộc mới.
- Đổi tên cột trong một lần triển khai → bản code cũ còn chạy trong lúc triển khai gọi tên cũ và lỗi.
- Hàm quay lui để trống hoặc viết cho có → lúc cần quay lui mới biết không chạy.

## Công cụ

- squawk (lint migration PostgreSQL), strong_migrations (Rails), django-migration-linter.
- `EXPLAIN`, đếm dòng vi phạm trên bản sao dữ liệu.

## Nguồn

- [Martin Fowler — Parallel Change (expand / contract)](https://martinfowler.com/bliki/ParallelChange.html)
- [PostgreSQL — CREATE INDEX CONCURRENTLY](https://www.postgresql.org/docs/current/sql-createindex.html#SQL-CREATEINDEX-CONCURRENTLY)
- [PostgreSQL — ALTER TABLE (NOT VALID, VALIDATE CONSTRAINT)](https://www.postgresql.org/docs/current/sql-altertable.html)
- [squawk](https://squawkhq.com/)
- [MySQL — The utf8mb4 Character Set](https://dev.mysql.com/doc/refman/8.4/en/charset-unicode-utf8mb4.html)
