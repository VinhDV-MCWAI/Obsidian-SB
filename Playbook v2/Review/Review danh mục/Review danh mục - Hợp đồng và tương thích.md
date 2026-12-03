---
chu_de: review-danh-muc-hop-dong-tuong-thich
cap_nhat: 2026-12-03
---
# Review danh mục - Hợp đồng và tương thích

## Mô tả

**Tác dụng:** mọi thứ nơi khác đang dựa vào (API, sự kiện, webhook, cấu hình, biến môi trường, tên trường, key đa ngôn ngữ, phiên bản thư viện) vẫn khớp ở cả hai đầu, và bên đang dùng bản cũ không bị hỏng. Lỗi loại này thường không báo gì: trường đổi tên thì client hiển thị rỗng.

**Dùng khi:** thay đổi chạm tới route, tham số, dạng phản hồi API, sự kiện / hàng đợi / webhook, cấu hình, biến môi trường, key đa ngôn ngữ, tên trường form / DB, phiên bản thư viện. Đổi cấu trúc DB theo hai bước: [[Review dữ liệu - Migration và seeder#Quy ước]].

## Quy ước

- Đổi thứ nơi khác đang dùng → sửa mọi chỗ dùng trong cùng thay đổi, ghi vào mô tả PR ([[Git - Pull request#Mẫu mô tả PR]]).
- Có đặc tả (OpenAPI, GraphQL schema, protobuf) thì đặc tả là gốc. File sinh từ đặc tả (kiểu dữ liệu, client API) phải **sinh lại**, không sửa tay.
- Phá tương thích chỉ khi đã có quyết định; đánh dấu rõ trong commit ([[Git - Commit]]); có hướng dẫn nâng cấp và thời hạn ngừng hỗ trợ bản cũ.
- Nâng thư viện bản lớn (major) để thành PR riêng.

## Checklist

### Khớp hai đầu

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Kiểu / client sinh từ đặc tả đã sinh lại, không còn khác biệt | Web, API | Tự động: CI chạy lệnh sinh rồi `git diff --exit-code` | Chắc chắn | CI | Đặc tả API, kiểu sinh ra |
| Code đúng với đặc tả: route, tham số, dạng phản hồi, mã lỗi | API | Test hợp đồng (Pact, kiểm phản hồi theo schema); AI review | Chắc chắn khi có test; không thì Có căn cứ | CI | Route, phản hồi |
| Tên trường khớp suốt chuỗi: form ↔ request ↔ validate ↔ DB / API ↔ phản hồi ↔ hiển thị | Web, API | Type check khi kiểu dùng chung hoặc sinh từ đặc tả; không thì AI review lần theo chuỗi | Chắc chắn khi kiểu dùng chung; không thì Có căn cứ | CI; Review AI | Tên trường |
| Route ↔ link / điều hướng; selector ↔ markup | Web | Test đầu-cuối; AI review tìm nơi dùng | Chắc chắn khi có test; không thì Có căn cứ | CI; Review AI | Route, class / id dùng trong code |
| Sự kiện / hàng đợi / webhook: bên gửi và bên nhận cùng dạng dữ liệu, cùng tên sự kiện | API, Service, Bên thứ ba | Schema dùng chung hoặc test hợp đồng; AI review | Chắc chắn khi có schema / test; không thì Có căn cứ | CI; Review AI | Sự kiện, payload |
| Key đa ngôn ngữ dùng trong code có trong từ điển của **mọi** ngôn ngữ; không còn key thừa | Web, Extension | Tự động: công cụ kiểm key của thư viện i18n (i18next-parser, vue-i18n-extract…) | Chắc chắn | CI | Chữ hiển thị, từ điển |
| Định dạng chung giữa hai đầu thống nhất: ngày giờ (ISO 8601, múi giờ), số tiền, mã lỗi | API | AI review | Có căn cứ | Review AI | Trường ngày, tiền, lỗi |
| Giá trị phải chép tay giữa hai đầu (không sinh được từ đặc tả) ghi nguồn gốc ngay cạnh và có test so hai bên | API | Test; AI review | Chắc chắn khi có test; không thì Có căn cứ | CI; Review AI | Enum, giới hạn, hằng dùng ở cả hai đầu |

### Bên đang dùng bản cũ

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Không phá tương thích ngoài ý muốn: không xoá / đổi tên / đổi kiểu / đổi nghĩa trường đang dùng; trường mới là tuỳ chọn | API | Công cụ hỗ trợ: so đặc tả với nhánh chính (`oasdiff breaking`, `graphql-inspector diff`, `buf breaking`) | Cần xem cảnh báo | CI | Đặc tả, phản hồi API |
| Client cũ vẫn chạy: app đã phát hành, dịch vụ khác, tab trình duyệt đang mở bản cũ | API, Web | Review thủ công: liệt kê bên dùng | Cần người | Review PR | API dùng chung |
| Tab đang mở bản cũ sau deploy: file JS chia nhỏ (chunk) cũ còn tải được, hoặc lỗi tải chunk thì tải lại trang | Web | AI review cấu hình build / deploy; kiểm thử thủ công | Cần người | Review PR | Build, deploy giao diện |
| Tin nhắn cũ còn trong hàng đợi vẫn xử lý được sau khi đổi dạng; bên nhận bỏ qua trường lạ, không lỗi | Service | AI review; test với payload cũ | Chắc chắn khi có test | CI | Dạng tin nhắn, bên nhận |
| Phá tương thích có đánh dấu, có phiên bản API mới hoặc báo ngừng hỗ trợ (header `Deprecation` / `Sunset`), có hướng dẫn nâng cấp | API, Thư viện | Review thủ công | Cần người | Review PR | Thay đổi phá tương thích |

### Cấu hình và biến môi trường

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Giá trị đổi theo môi trường (URL, cổng, khoá, đường dẫn) đọc qua lớp cấu hình, không viết thẳng trong code | Mọi | AI review | Có căn cứ | Review AI | URL, cổng, đường dẫn trong code |
| Biến mới có đủ ở: nơi đọc, `.env.example`, cấu hình CI / triển khai, tài liệu chạy local | Mọi | AI review; so `.env` với `.env.example` ở hook `post-merge` | Có căn cứ | Review AI | Biến môi trường, cấu hình |
| Ứng dụng kiểm biến môi trường lúc khởi động (thiếu / sai kiểu thì dừng ngay với thông báo rõ) | API, Service, Web | AI review; test khởi động thiếu biến | Có căn cứ | Review AI | Đọc biến môi trường |
| Đổi tên / bỏ biến: môi trường đang chạy đã được cập nhật trước khi deploy | Hạ tầng | Review thủ công | Cần người | Review PR | Đổi tên, bỏ biến |

### Nâng thư viện

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Chỉ đổi thư viện cần cho việc này; không nâng thư viện ngoài phạm vi | Mọi | AI review diff file khai báo thư viện | Có căn cứ | Review AI | File khai báo thư viện |
| Đã đọc changelog: thay đổi phá tương thích, hành vi mặc định đổi, bản runtime tối thiểu (Node / PHP / Python) | Mọi | AI review changelog; người xác nhận | Có căn cứ | Review AI | Nâng thư viện |
| Đã xét ảnh hưởng tới giao diện (component, style đổi mặc định), logic, thư viện khác (peer dependency) | Mọi | Công cụ hỗ trợ: cảnh báo peer dependency khi cài, `npm ls`; kiểm thử thủ công giao diện | Cần người | Review PR | Nâng thư viện |
| Runtime khai báo khớp nơi chạy (`engines` trong `package.json`, `require.php` trong `composer.json`, `requires-python`) | Thư viện, Mọi | AI review | Có căn cứ | Review AI | Nâng runtime, nâng thư viện |

Lockfile khớp khai báo và CI cài theo lockfile: [[Review bảo mật - Bí mật, cấu hình và thư viện#Thư viện]].

## Bẫy

- Đổi tên trường ở server, client vẫn đọc tên cũ → hiển thị rỗng, không lỗi nào báo, máy không bắt được nếu kiểu không dùng chung.
- Đặc tả sinh từ code thiếu thứ bộ sinh không tự thấy: phản hồi lỗi (403, 404, 429), luật viết bằng đối tượng luật riêng → client tin đặc tả mà làm sai. Khai báo bổ sung và kiểm lại phần quan trọng.
- Comment "tự đồng bộ" trên code thực ra chép tay → mọi người tin là đã đồng bộ.
- Nâng bản vá (patch) tưởng an toàn nhưng thư viện đổi hành vi mặc định → giao diện / logic đổi âm thầm.
- Sửa tay file sinh ra từ đặc tả → lần sinh sau mất sửa đổi.

## Công cụ

- oasdiff (OpenAPI), graphql-inspector (GraphQL), buf (protobuf): so đặc tả, báo thay đổi phá tương thích.
- Pact: test hợp đồng do bên dùng định nghĩa.
- openapi-typescript và các bộ sinh client: sinh kiểu từ đặc tả.
- i18next-parser, vue-i18n-extract: tìm key thiếu / thừa.

## Nguồn

- [Semantic Versioning](https://semver.org/)
- [oasdiff](https://github.com/oasdiff/oasdiff)
- [Pact — Introduction](https://docs.pact.io/)
- [Martin Fowler — Tolerant Reader](https://martinfowler.com/bliki/TolerantReader.html)
- [RFC 8594 — The Sunset HTTP Header Field](https://www.rfc-editor.org/rfc/rfc8594)
