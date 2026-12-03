---
chu_de: coding-db
cap_nhat: 2026-12-04
---
# Coding - DB

## Mô tả

**Tác dụng:** bảng, cột, ràng buộc, migration và truy vấn theo một chuẩn; dữ liệu sai bị DB chặn chứ không chỉ code chặn.

**Dùng khi:** thiết kế bảng; viết migration; viết truy vấn mới. Dự án đã có quy ước thì theo dự án. Review soi ở [[Review dữ liệu - Toàn vẹn, xoá và sao lưu]], [[Review dữ liệu - Migration và seeder]], [[Review hiệu năng - Truy vấn, xử lý và chịu tải#Truy vấn]].

## Quy ước

### Đặt tên

| Thứ | Quy ước | Ví dụ |
|---|---|---|
| Bảng | `snake_case`, số nhiều | `order_items` |
| Khoá ngoại | `<bảng số ít>_id` | `order_id` |
| Bảng nối | `<a>_<b>`, theo thứ tự chữ cái | `role_user` |
| Thời gian | `created_at`, `updated_at`, `deleted_at`; `<việc>_at` | `paid_at` |
| Boolean | `is_` / `has_` | `is_active` |
| Index | `<bảng>_<cột>_index`, `<bảng>_<cột>_unique` | `users_email_unique` |

Framework có quy ước sẵn (Laravel, Django, Rails) thì theo framework.

### Ràng buộc và kiểu

- Ràng buộc quan trọng (unique, khoá ngoại, `NOT NULL`, `CHECK`) đặt **ở DB**. Kiểm trùng ở code mà thiếu unique index → hai request cùng lúc vẫn tạo trùng.
- Unique không phân biệt hoa thường: index trên `lower(col)`, hoặc lưu sẵn dạng đã chuẩn hoá ([[Coding - Validate#Chuẩn hoá]]).
- Unique đúng phạm vi: tên danh mục unique trong cùng cha (`UNIQUE (parent_id, name)`), không unique cả bảng.
- Khoá ngoại có hành vi rõ: `RESTRICT` mặc định; `CASCADE` chỉ khi con vô nghĩa nếu thiếu cha; `SET NULL` khi con sống được một mình.
- Cột bắt buộc: `NOT NULL` + giá trị mặc định khi hợp lý. Độ dài cột ≥ giới hạn validate.
- Thời gian lưu UTC, kiểu có múi giờ (`timestamptz`) hoặc 64-bit; ngày thuần (ngày sinh) dùng `DATE`, không chuyển múi giờ.
- Tiền: số nguyên theo đơn vị nhỏ nhất hoặc `DECIMAL(p,s)`, không số thực.
- Enum lưu giá trị ổn định, không lưu nhãn ([[Coding - Dùng chung giữa FE và BE#Hằng số và enum]]).
- MySQL: bộ mã `utf8mb4`, không `utf8`.

### Xoá mềm

- Dùng cho dữ liệu người dùng tạo; quy trình xoá, thùng rác, nhật ký ở [[Coding giải pháp - Xoá, thùng rác và nhật ký thay đổi]].
- Mọi truy vấn lọc bản ghi đã xoá qua phạm vi chung của model, kể cả truy vấn viết tay, báo cáo, xuất file.
- Unique chỉ tính bản ghi chưa xoá (index một phần `WHERE deleted_at IS NULL`), để xoá xong tạo lại được cùng giá trị.
- Bảng lớn mà phần lớn truy vấn chỉ đọc bản ghi còn hiệu lực: index một phần chỉ chứa bản ghi đó → index nhỏ, tìm nhanh hơn.

### Migration

- Chạy được trên DB trống **và** trên dữ liệu đang có; có đường lui hoặc ghi rõ vì sao không.
- Không sửa migration đã chạy ở môi trường chung; tạo migration mới.
- Migration dữ liệu tách khỏi migration cấu trúc.
- Đổi tên / xoá / đổi kiểu cột trên bảng đang dùng: **mở rộng → chuyển → thu hẹp** qua nhiều lần phát hành: thêm cột mới → code ghi cả hai → chuyển dữ liệu → code chỉ đọc cột mới → xoá cột cũ.
- Không chạy quay lui trên DB dev / chung có dữ liệu khi chưa hỏi; thử trên DB test.

### Truy vấn

- Index cho cột lọc, sắp xếp, nối bảng. Truy vấn chậm: xem `EXPLAIN ANALYZE` trước khi đoán.
- Không N+1: nạp quan hệ trước; bật cảnh báo N+1 ở dev ([[#Thiết lập]]).
- Danh sách luôn phân trang ([[Coding - Validate#Tham số danh sách]]); bảng lớn phân trang sâu dùng con trỏ (`WHERE id > ?`).
- Truy vấn chạy nhiều chỉ lấy cột cần.
- Tham số qua binding, không ghép chuỗi; tên cột sắp xếp lấy từ danh sách cho phép.
- Ghi nhiều bảng trong một nghiệp vụ: một giao dịch ([[Coding - Lỗi, log và phản hồi API#Giao dịch]]).

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Khoá chính | Số nguyên 64-bit tự tăng | Id lộ ra ngoài mà không muốn đoán được, hoặc sinh id ở client / nhiều DB → UUIDv7 / ULID | Migration |
| Xoá | Xoá mềm cho dữ liệu người dùng tạo; xoá cứng cho dữ liệu kỹ thuật (phiên, token) | Luật yêu cầu xoá hẳn dữ liệu cá nhân → xoá cứng / ẩn danh hoá | Model |
| Khoá ngoại khi xoá cha | `RESTRICT` | Con vô nghĩa khi thiếu cha → `CASCADE` | Migration |
| Tiền | Số nguyên đơn vị nhỏ nhất | Cần nhiều chữ số thập phân (tỉ giá, đơn giá nhỏ) → `DECIMAL` | Migration |
| Cảnh báo N+1 ở dev | Bật | — | Cấu hình framework |

## Thiết lập

Unique bỏ qua bản ghi đã xoá mềm, không phân biệt hoa thường:

```sql
-- PostgreSQL, SQLite
CREATE UNIQUE INDEX users_email_unique ON users (lower(email)) WHERE deleted_at IS NULL;

-- MySQL 8 (không có index một phần): cột sinh ra, NULL không tính trùng
ALTER TABLE users
  ADD COLUMN email_active VARCHAR(254)
    AS (IF(deleted_at IS NULL, lower(email), NULL)) STORED,
  ADD UNIQUE INDEX users_email_active_unique (email_active);
```

Chặn N+1 ở dev / test:
- Laravel: `Model::preventLazyLoading(! app()->isProduction());` trong `AppServiceProvider::boot()`.
- Django: `assertNumQueries` trong test; nplusone hoặc django-zeal ở dev.
- Node ORM: bật log truy vấn ở dev, đếm truy vấn trong test.

Cú pháp MySQL ở trên **chưa chạy thử**.

## Bẫy

- Kiểm độ dài cột theo byte (`VARCHAR` của một số DB cũ) trong khi validate theo ký tự → chữ có dấu bị cắt.
- Thêm cột `NOT NULL` không có mặc định vào bảng có dữ liệu → migration lỗi ở production, chạy được ở dev trống.
- Thêm unique khi dữ liệu đang có đã trùng → migration lỗi; dọn dữ liệu trước.
- Tạo index trên bảng lớn khoá ghi → dùng `CREATE INDEX CONCURRENTLY` (PostgreSQL) / `ALGORITHM=INPLACE, LOCK=NONE` (MySQL).
- Rollback một migration xoá luôn cột vừa có dữ liệu thật.
- Lọc "đến ngày 26" bằng `<= '2026-10-26'` trên cột có giờ → mất dữ liệu cả ngày 26. Dùng `< '2026-10-27'`.

## Nguồn

- [PostgreSQL — Partial Indexes](https://www.postgresql.org/docs/current/indexes-partial.html)
- [MySQL — Generated Columns](https://dev.mysql.com/doc/refman/8.0/en/create-table-generated-columns.html)
- [Laravel — Eloquent: preventing lazy loading](https://laravel.com/docs/eloquent-relationships#preventing-lazy-loading)
- [Expand and contract (Martin Fowler — Parallel Change)](https://martinfowler.com/bliki/ParallelChange.html)
