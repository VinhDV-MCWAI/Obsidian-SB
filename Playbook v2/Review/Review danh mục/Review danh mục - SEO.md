---
chu_de: review-danh-muc-seo
cap_nhat: 2026-12-03
---
# Review danh mục - SEO

## Mô tả

**Tác dụng:** trang công khai được công cụ tìm kiếm thu thập, lập chỉ mục và hiển thị đúng; link cũ không chết khi đổi URL; trang không muốn công khai không lọt vào kết quả tìm kiếm.

**Dùng khi:** thay đổi chạm tới trang công khai, route / URL / slug, thẻ `head`, cách render (server / client), `robots.txt`, sitemap, chuyển hướng, trang nhiều ngôn ngữ. Trang sau đăng nhập bỏ qua nhóm này (chỉ cần chắc nó không bị lập chỉ mục).

Nơi khác:

- Tốc độ tải trang, Core Web Vitals: [[Review hiệu năng - Tải trang và hiển thị]].
- `title` riêng của trang, heading đúng thứ bậc, `alt` của ảnh, link nội bộ bằng thẻ `a` có `href` (công cụ tìm kiếm chỉ đi theo link thật): [[Review giao diện - Truy cập được#Đánh dấu và nội dung]].

## Quy ước

- Nội dung cần được tìm thấy phải có trong HTML server trả về (render ở server hoặc dựng sẵn), không chỉ sinh ra sau khi chạy script.
- Mỗi nội dung có **một** URL chính; URL khác cùng nội dung trỏ về bằng `canonical` hoặc chuyển hướng 301.

## Checklist

### Thẻ và nội dung

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Mỗi trang có `meta description` riêng, mô tả đúng nội dung | Web | Tự động một phần: Lighthouse (có / không); AI review nội dung | Cần xem cảnh báo | CI; Review AI | Trang mới, template `head` |
| Nội dung cần index có trong HTML trả về | Web | Tự động: test lấy HTML thô (`curl`, request không chạy script) và tìm nội dung chính | Chắc chắn khi có test; không thì Có căn cứ | CI | Cách render, trang công khai mới |
| Có `<meta name="viewport">`; trang dùng được trên điện thoại | Web | Tự động: Lighthouse | Chắc chắn | CI | Template `head` |
| Dữ liệu có cấu trúc (JSON-LD theo schema.org) đúng loại trang, khớp nội dung hiện trên trang | Web | Công cụ hỗ trợ: Rich Results Test, Schema Markup Validator | Cần xem cảnh báo | Review PR | Trang sản phẩm, bài viết, FAQ… |
| Thẻ chia sẻ mạng xã hội (Open Graph: `og:title`, `og:image`…) có và đúng | Web | Kiểm thử thủ công bằng công cụ xem trước chia sẻ | Cần người | Review PR | Trang hay được chia sẻ |

### Thu thập và lập chỉ mục

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Đổi URL / slug có chuyển hướng 301 từ URL cũ sang URL mới; không chuỗi chuyển hướng nhiều bước | Web | Test gọi URL cũ kiểm mã 301 và đích; AI review | Chắc chắn khi có test; không thì Có căn cứ | CI; Review AI | Route, slug, cấu trúc URL |
| URL chính có `canonical` đúng; tham số lọc / sắp xếp / theo dõi không tạo trang trùng được index | Web | AI review; Lighthouse | Có căn cứ | Review AI | Route có tham số, trang danh sách |
| Trang không tồn tại trả mã 404 thật (không trả 200 với chữ "không tìm thấy") | Web, API | Test | Chắc chắn khi có test | CI | Route động, trang lỗi |
| Trang không muốn công khai có `noindex` (hoặc cần đăng nhập); `robots.txt` không chặn nhầm trang / CSS / JS cần cho hiển thị | Web | AI review; Search Console | Có căn cứ | Review AI | `robots.txt`, trang mới |
| Môi trường staging / thử không bị lập chỉ mục (yêu cầu đăng nhập hoặc `noindex` toàn bộ) và không lẫn cấu hình đó lên production | Web, Hạ tầng | AI review cấu hình theo môi trường; smoke sau deploy kiểm production không có `noindex` | Chắc chắn khi smoke kiểm | Sau deploy | Cấu hình theo môi trường |
| Trang công khai mới có trong sitemap; trang đã xoá được bỏ khỏi sitemap | Web | AI review; Search Console | Có căn cứ | Review AI | Trang mới, xoá trang |
| Trang nhiều ngôn ngữ có `hreflang` hai chiều, mỗi ngôn ngữ một URL | Web | AI review; Search Console | Có căn cứ | Review AI | Trang nhiều ngôn ngữ |

## Bẫy

- Đổi slug khi sửa tiêu đề bài viết mà không giữ chuyển hướng → link chia sẻ và kết quả tìm kiếm chết.
- `noindex` của staging lọt lên production qua biến môi trường chép nhầm → trang biến khỏi kết quả tìm kiếm sau vài ngày.
- Nội dung chỉ có sau khi chạy script, trang trả về HTML rỗng → lập chỉ mục chậm hoặc thiếu.

## Công cụ

- Lighthouse (mục SEO), Google Search Console (kiểm tra URL, báo cáo lập chỉ mục, sitemap).
- Rich Results Test, Schema Markup Validator.
- `curl -I` để xem mã trạng thái và chuyển hướng.

## Nguồn

- [Google Search Central — SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide)
- [Google Search Central — Redirects and Google Search](https://developers.google.com/search/docs/crawling-indexing/301-redirects)
- [Google Search Central — Canonicalization](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls)
- [Google Search Central — JavaScript SEO basics](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics)
- [Google Search Central — Localized versions (hreflang)](https://developers.google.com/search/docs/specialty/international/localized-versions)
