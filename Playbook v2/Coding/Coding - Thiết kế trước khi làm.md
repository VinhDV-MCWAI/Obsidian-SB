---
chu_de: coding-thiet-ke
cap_nhat: 2026-12-04
---
# Coding - Thiết kế trước khi làm

## Mô tả

**Tác dụng:** việc nhiều lớp được thiết kế đủ để duyệt trước khi sửa code: luồng lỗi, quyền, đổi DB, hợp đồng API lộ ra trên giấy chứ không lộ ra lúc review. Chỉ làm loại thiết kế việc cần.

**Dùng khi:** việc thêm tính năng nhiều lớp, đổi DB, màn hình mới, quy trình nhiều trạng thái, tích hợp dịch vụ ngoài. Thiết kế là phần mở rộng của plan AI trình trước khi sửa ([[Công cụ AI - Quy tắc cho AI]]); sửa lỗi, việc nhỏ không cần. Ca kiểm lấy từ thiết kế ở [[Test - Ca kiểm cho một việc]].

## Quy ước

### Cần thiết kế nào

| Việc | Use case | Luồng | ERD | Giao diện | API |
|---|---|---|---|---|---|
| Tính năng mới nhiều lớp | ✔ | ✔ | Khi đổi DB | Khi có màn hình | ✔ |
| Thêm / đổi bảng, cột | — | — | ✔ | — | Khi API đổi |
| Màn hình mới / đổi lớn | — | Khi nhiều bước | — | ✔ | Khi gọi API mới |
| Quy trình nhiều trạng thái (duyệt, đơn hàng) | ✔ | ✔ trạng thái | ✔ | — | — |
| Tích hợp dịch vụ ngoài, việc nền | — | ✔ tuần tự | — | — | ✔ |

Loại bỏ qua: ghi một câu vì sao.

- Viết **bằng văn bản**: bảng, khung chữ, Mermaid; nằm cạnh code, diff được.
- Mỗi thiết kế trả lời một câu hỏi, đọc hết trong một màn hình; ghi giả định và câu hỏi mở.
- Duyệt xong mới sửa code. Thiết kế đã duyệt đặt vào `docs/` của dự án ([[Git - Khởi tạo repo]]), không để trôi trong chat; code đổi thì sửa thiết kế theo.

### Use case

| Mục | Ghi |
|---|---|
| Tên | Động từ + đối tượng ("Khôi phục bài viết từ thùng rác") |
| Tác nhân, điều kiện trước | Vai trò; quyền, trạng thái dữ liệu cần có |
| Luồng chính | Bước đánh số: người dùng làm → hệ thống phản hồi |
| Luồng phụ / lỗi | 2a, 3a…: khi nào, hệ thống làm gì, **mã lỗi / thông báo** nào |
| Điều kiện sau, quy tắc nghiệp vụ | Trạng thái sau khi xong; giới hạn, công thức, ai thấy gì |

### Luồng

| Sơ đồ | Dùng khi | Phải có |
|---|---|---|
| Lưu đồ | Nhiều nhánh quyết định | Mọi nhánh lỗi |
| Tuần tự | Nhiều phần gọi nhau (giao diện → API → DB → dịch vụ ngoài / hàng đợi) | Phần nào trong giao dịch, phần nào sau commit; chỗ có thể đứt giữa chừng và cách xử lý |
| Trạng thái | Đối tượng có vòng đời | Mỗi mũi tên có tên hành động; chuyển không cho phép → lỗi trả về |

```mermaid
stateDiagram-v2
  [*] --> Draft
  Draft --> Published: publish
  Published --> Draft: unpublish
  Draft --> Trashed: delete
  Published --> Trashed: delete
  Trashed --> Draft: restore
```

### ERD

Sơ đồ Mermaid `erDiagram` + bảng cột cho mỗi bảng mới / đổi:

| Cột | Kiểu | Null | Mặc định | Ràng buộc / index | Ghi chú |
|---|---|---|---|---|---|

Kèm: hành vi khoá ngoại khi xoá cha, unique ở DB, index cho cột lọc / sắp xếp, xoá mềm hay xoá hẳn, cách chuyển dữ liệu đang có và đường quay lui ([[Coding - DB]]).

### Giao diện

Khung chữ đủ thấy bố cục:

```
┌ Tên trang ................................ [+ Thêm] ┐
│ [Tìm kiếm________]  [Trạng thái ▾]                  │
│ Tên            | Trạng thái | Cập nhật   | ⋯        │
│                                    ‹ 1 2 3 ›         │
└──────────────────────────────────────────────────────┘
```

Kèm: trạng thái (tải, rỗng, lỗi, không có quyền); mỗi nút → hành động → có xác nhận không → thông báo gì; trường form + luật validate; kích cỡ màn hình; chữ dài nhất khi đa ngôn ngữ ([[Coding - Giao diện]]).

### API

| Phương thức + đường dẫn | Quyền | Đầu vào (luật validate) | Thành công | Lỗi (HTTP + mã lỗi) |
|---|---|---|---|---|

Khung phản hồi theo [[Coding - Lỗi, log và phản hồi API]]. Đổi API đang có nơi gọi → kiểm tương thích ở [[Review danh mục - Hợp đồng và tương thích]] và hỏi trước ([[Công cụ AI - Quy tắc cho AI]]).

## Checklist

- [ ] Chỉ có loại thiết kế việc cần; loại bỏ qua có lý do.
- [ ] Khớp tiêu chí chấp nhận của yêu cầu.
- [ ] Luồng lỗi và quyền có mặt trong use case / luồng / API.
- [ ] Đổi DB có ERD + bảng cột + cách chuyển dữ liệu + đường quay lui.
- [ ] Giao diện có đủ trạng thái, không chỉ "có dữ liệu".
- [ ] Đã duyệt và nằm trong `docs/` của dự án.

## Bẫy

- Sơ đồ đẹp nhưng thiếu luồng lỗi.
- ERD quên dữ liệu đang có và đường quay lui.
- Vẽ đủ bộ cho việc nhỏ → tốn thời gian, không ai đọc.
- Thiết kế không sửa khi code đổi → sai còn tệ hơn không có.

## Nguồn

- [Mermaid — State diagrams](https://mermaid.js.org/syntax/stateDiagram.html), [Entity Relationship Diagrams](https://mermaid.js.org/syntax/entityRelationshipDiagram.html)
