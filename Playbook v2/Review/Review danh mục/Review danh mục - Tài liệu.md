---
chu_de: review-danh-muc-tai-lieu
cap_nhat: 2026-12-03
---
# Review danh mục - Tài liệu

## Mô tả

**Tác dụng:** tài liệu đi kèm code (README, tài liệu API, tài liệu tính năng, ghi chú phát hành, quyết định thiết kế) khớp với code sau thay đổi, nên người mới cài được, người dùng API gọi đúng, nhóm sau biết vì sao làm vậy.

**Dùng khi:** thay đổi chạm tới cách cài / chạy, biến môi trường, API, hành vi người dùng thấy, quyết định kiến trúc, cách vận hành; thêm / sửa file Markdown. Quy định đi kèm trong cùng PR: [[Git - Pull request#Quy ước]].

Nơi khác:

- Comment trong code, mô tả hàm public: [[Review mã nguồn - Thiết kế, đặt tên và comment]].
- Tài liệu không còn nhắc thứ đã xoá / đổi tên: [[Review mã nguồn - Code thừa, xoá và thêm đủ]].
- Đặc tả API là gốc, kiểu sinh lại: [[Review danh mục - Hợp đồng và tương thích#Khớp hai đầu]].
- Biến môi trường mới có trong `.env.example`: [[Review danh mục - Hợp đồng và tương thích#Cấu hình và biến môi trường]].

## Quy ước

- Tài liệu đổi **trong cùng PR** với code nó mô tả, không để "làm sau".
- Có thể sinh từ code (tài liệu API từ đặc tả, ghi chú phát hành từ commit) thì sinh, không viết tay song song.

## Checklist

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| README đủ để người mới cài và chạy từ đầu ([[Git - Khởi tạo repo#README]]); lệnh trong README còn chạy được sau thay đổi | Mọi | AI review so lệnh với script / cấu hình; người mới thử theo README | Có căn cứ | Review AI | Cách cài, script, cấu hình, phiên bản runtime |
| Tài liệu tính năng / hướng dẫn dùng cập nhật theo hành vi mới | Mọi | AI review: tìm tài liệu nhắc tới phần bị đổi | Có căn cứ | Review AI | Hành vi người dùng thấy |
| Tài liệu API (sinh từ đặc tả hoặc viết tay) khớp route, tham số, phản hồi, mã lỗi mới; có ví dụ | API, Thư viện | Tự động khi sinh từ đặc tả; không thì AI review | Chắc chắn khi sinh; không thì Có căn cứ | CI; Review AI | API |
| Thay đổi người dùng / bên dùng cần biết có trong ghi chú phát hành ([[Git - Tag, phiên bản và release#Ghi chú phát hành]]): phá tương thích, cách nâng cấp, việc làm khi deploy | Mọi | Tự động một phần: sinh từ commit (release-please); AI review phần cần viết thêm | Cần xem cảnh báo | Review PR | Thay đổi phá tương thích, việc khi deploy |
| Quyết định thiết kế / kiến trúc khó đảo ngược có ghi lại lý do và phương án đã bỏ (ADR) | Mọi | Review thủ công | Cần người | Review PR | Chọn công nghệ, đổi kiến trúc |
| Cách vận hành mới (việc nền, cảnh báo, việc tay khi sự cố) có hướng dẫn xử lý | Service, Hạ tầng | Review thủ công | Cần người | Review PR | Việc nền, cảnh báo mới, quy trình vận hành |
| Markdown đúng định dạng; link trong tài liệu không chết | Mọi | Tự động: markdownlint, lychee (kiểm link) | Chắc chắn | CI | File Markdown |
| Ví dụ code trong tài liệu chạy được với bản hiện tại | Thư viện, API | Tự động khi ví dụ được chạy như test (doctest…); không thì kiểm thử thủ công | Chắc chắn khi chạy như test; không thì Cần người | CI / Review PR | Ví dụ code, API công khai |
| Cấu hình review của dự án ([[Review áp dụng - Cấu hình review của dự án#File cấu hình review]]) cập nhật khi thêm công cụ / đổi hồ sơ dự án | Mọi | AI review | Có căn cứ | Review AI | Công cụ kiểm tra, hồ sơ dự án |

## Bẫy

- Đổi tên biến môi trường, README vẫn hướng dẫn tên cũ → người mới cài không chạy được, không ai báo.
- Viết tài liệu API tay song song với đặc tả → hai bản lệch nhau sau vài lần sửa.

## Công cụ

- markdownlint (`markdownlint-cli2`), lychee (kiểm link chết).
- Bộ sinh tài liệu API từ đặc tả (Redoc, Swagger UI, Scalar); release-please sinh ghi chú phát hành.

## Nguồn

- [Keep a Changelog](https://keepachangelog.com/)
- [Michael Nygard — Documenting Architecture Decisions (ADR)](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
- [markdownlint](https://github.com/DavidAnson/markdownlint)
- [lychee](https://github.com/lycheeverse/lychee)
