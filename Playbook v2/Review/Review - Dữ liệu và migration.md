---
chu_de: review-du-lieu
cap_nhat: 2026-12-02
---
# Review - Dữ liệu và migration

## Mô tả

**Tác dụng:** khi đọc diff, kiểm thay đổi cấu trúc DB chạy được trên dữ liệu thật, quay lui được, triển khai không làm gãy bản code đang chạy; dữ liệu ghi / xoá đúng, đủ, nhất quán.

**Dùng khi:** thay đổi chạm tới migration, cấu trúc bảng, ghi / xoá dữ liệu, dữ liệu mẫu (seed) ([[Review - Quy trình#Các mặt cần soi]]). Tốc độ truy vấn (N+1, index, phân trang): [[Review - Hiệu năng]].

## Quy ước

- Máy (CI) chỉ chạy migrate trên DB trống. Migration chạm bảng đã có dữ liệu → chạy thử cả migrate và quay lui trên bản sao dữ liệu giống thật, ghi kết quả vào báo cáo.
- Lúc triển khai, code cũ và cấu trúc mới chạy cùng lúc. Đổi cấu trúc mà code đang chạy còn dùng → **làm theo hai bước** (expand / contract): lần triển khai đầu thêm cái mới, code dùng được cả cũ lẫn mới; lần sau mới bỏ cái cũ.

## Checklist

### Migration

- [ ] BE · Có bước quay lui; quay lui không làm mất dữ liệu ngoài ý muốn.
- [ ] BE · Thêm cột bắt buộc vào bảng đã có dữ liệu → có giá trị mặc định hoặc bước điền dữ liệu.
- [ ] BE · Thêm ràng buộc duy nhất / không rỗng → dữ liệu đang có đã thoả, hoặc có bước dọn trước.
- [ ] BE · Đổi tên / xoá cột / bảng theo hai bước; bước xoá chỉ làm khi code đang chạy không còn dùng.
- [ ] BE · Migration trên bảng lớn không khoá bảng lâu: tạo index không khoá (ví dụ `CREATE INDEX CONCURRENTLY` của PostgreSQL), chia nhỏ cập nhật dữ liệu.
- [ ] BE · Migration xoá / biến đổi dữ liệu không đảo ngược được → đã ghi rõ trong PR, có bản sao lưu trước khi chạy.
- [ ] BE · Không sửa migration đã chạy ở môi trường khác; thay đổi tiếp theo là migration mới.
- [ ] BE · Seed / dữ liệu mẫu đúng nghiệp vụ và khớp cấu trúc mới (chạy được là việc của máy).

### Ghi và xoá dữ liệu

- [ ] BE · Ràng buộc (khoá ngoại, duy nhất, không rỗng) đặt ở DB, không chỉ ở code.
- [ ] BE · Ghi nhiều bước nằm trong giao dịch; gửi ra ngoài sau khi giao dịch xong.
- [ ] BE · Xoá theo quy ước dự án (xoá mềm / thùng rác); dọn cả file / object / bản ghi phụ đi kèm.
- [ ] BE · Xoá cha thì con xử lý đúng ý (xoá theo, đặt null, hoặc chặn).
- [ ] BE · Dữ liệu cá nhân mới có thời hạn lưu / cách xoá theo yêu cầu của dự án.

## Bẫy

- Xoá bằng truy vấn trực tiếp (bỏ qua model / sự kiện của framework) → file / object đi kèm không được dọn.

## Nguồn

- [Martin Fowler — Parallel Change (expand / contract)](https://martinfowler.com/bliki/ParallelChange.html)
- [PostgreSQL — CREATE INDEX CONCURRENTLY](https://www.postgresql.org/docs/current/sql-createindex.html#SQL-CREATEINDEX-CONCURRENTLY)
