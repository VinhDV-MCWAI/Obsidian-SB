---
chu_de: review-hieu-nang-cache
cap_nhat: 2026-12-03
---
# Review hiệu năng - Cache

## Mô tả

**Tác dụng:** cache làm nhanh mà không trả dữ liệu cũ, không trả dữ liệu của người khác, và không làm sập DB khi hết hạn. Gồm cache trong ứng dụng (Redis, bộ nhớ, cache truy vấn) và cache ở trình duyệt / CDN / service worker. Lỗi cache thường chỉ lộ sau deploy hoặc khi dữ liệu đổi, test ít khi bắt được.

**Dùng khi:** thay đổi chạm tới đọc / ghi cache, dữ liệu đang được cache, header `Cache-Control`, cấu hình CDN, service worker, cách đặt tên file tĩnh khi build.

## Quy ước

- Mỗi cache trả lời được ba câu: **khoá** gồm những gì; **khi nào làm mới** (dữ liệu nguồn đổi thì xoá hay khoá có phiên bản); **hết hạn** sau bao lâu.
- Dữ liệu riêng của người dùng không đi qua cache dùng chung (CDN, proxy) trừ khi khoá có định danh người dùng.

## Checklist

### Cache ứng dụng

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Khoá cache có phiên bản dữ liệu (ví dụ id + `updated_at`) hoặc bị xoá khi dữ liệu nguồn đổi, ở **mọi** đường ghi (form, API, việc nền, script, nhập file) | API, Service | AI review: liệt kê mọi nơi ghi dữ liệu nguồn | Có căn cứ | Review AI | Cache mới, nơi ghi dữ liệu đang được cache |
| Dữ liệu liên quan đổi cũng làm mới cache: bảng con / bảng trung gian đổi thì cập nhật `updated_at` của bản ghi cha, hoặc xoá cache của cha | API, DB | AI review; test sửa bảng con rồi đọc lại | Chắc chắn khi có test; không thì Có căn cứ | CI; Review AI | Quan hệ của dữ liệu đang được cache |
| Khoá có đủ tham số làm kết quả khác nhau: người dùng / quyền, ngôn ngữ, múi giờ, bộ lọc, trang | API | AI review | Có căn cứ | Review AI | Khoá cache |
| Có thời hạn (TTL) phù hợp; cache hết hạn không làm dồn hàng loạt request vào DB cùng lúc (khoá khi tính lại, TTL lệch ngẫu nhiên, làm mới trước khi hết hạn) | API, Service | AI review | Có căn cứ | Review AI | Cache cho dữ liệu đọc nhiều |
| Không cache lỗi / kết quả rỗng do lỗi tạm thời (hoặc cache với TTL rất ngắn) | API, Service | AI review | Có căn cứ | Review AI | Cache kết quả gọi ngoài |
| Đổi dạng dữ liệu trong cache: khoá có phiên bản dạng, hoặc xoá cache khi deploy; bản code cũ / mới đọc được nhau trong lúc deploy | API, Service | AI review | Có căn cứ | Review AI | Đổi dạng đối tượng được cache |
| Cache trong bộ nhớ của tiến trình có giới hạn kích thước; nhiều máy chủ thì không lệch nhau (hoặc chấp nhận lệch có ghi rõ) | API, Service | AI review | Có căn cứ | Review AI | Cache trong bộ nhớ |

### Cache trình duyệt, CDN, service worker

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| File tĩnh có tên kèm mã băm nội dung, cache lâu (`Cache-Control: max-age=31536000, immutable`); HTML không cache lâu (`no-cache`) | Web, Hạ tầng | Tự động: cấu hình build sinh tên có mã băm; AI review header | Chắc chắn khi build có mã băm | CI; Review AI | Cấu hình build, cấu hình server / CDN |
| Phản hồi có dữ liệu riêng của người dùng có `Cache-Control: private` hoặc `no-store`; CDN không cache trang / API cần đăng nhập | Web, API, Hạ tầng | AI review; DAST (ZAP) báo header cache | Có căn cứ | Review AI; Định kỳ | API dữ liệu riêng, cấu hình CDN |
| Phản hồi khác nhau theo header (ngôn ngữ, mã hoá nén) có `Vary` đúng | API, Hạ tầng | AI review | Có căn cứ | Review AI | Trả nội dung theo header |
| Deploy xoá cache CDN cho file không có mã băm (HTML, `robots.txt`, ảnh giữ tên) | Hạ tầng | AI review script deploy | Có căn cứ | Review AI | Script deploy, cấu hình CDN |
| Service worker: bản mới được kích hoạt và người dùng nhận được (không kẹt bản cũ); cache của bản cũ được dọn | Web, Extension | Kiểm thử thủ công: deploy bản mới rồi mở lại trang | Cần người | Review PR | Service worker, PWA |

## Bẫy

- Xoá cache ở form sửa nhưng quên ở API / việc nền / nhập file cùng ghi bảng đó → dữ liệu cũ hiện mãi tới khi hết hạn.
- Khoá cache thiếu định danh người dùng → người B thấy dữ liệu của người A.
- Test chạy với cache tắt (driver `array` / `null`) → lỗi cache không bao giờ lộ trong CI.

## Công cụ

- Tab Network của DevTools (cột *Size* hiện *disk cache* / *memory cache*, xem header phản hồi).
- Lệnh xem khoá trong Redis (`redis-cli --scan --pattern`) khi thử ở local.

## Nguồn

- [MDN — HTTP caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching)
- [MDN — Cache-Control](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cache-Control)
- [web.dev — Service worker lifecycle](https://web.dev/articles/service-worker-lifecycle)
