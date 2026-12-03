---
chu_de: coding-giai-phap-url-seo
cap_nhat: 2026-12-04
---
# Coding giải pháp - URL và SEO

## Mô tả

**Tác dụng:** URL công khai dễ đọc và không chết khi đổi tên; trang tải nhanh, không phụ thuộc mạng bên thứ ba.

**Dùng khi:** trang công khai có slug; đổi tên / URL; dựng phần giao diện công khai. Luật ký tự của slug ở [[Coding - Validate#Theo loại trường]]. Review soi ở [[Review danh mục - SEO]], [[Review hiệu năng - Tải trang và hiển thị]].

## Quy ước

### Sinh slug

- Từ tên: chữ thường, bỏ dấu (`đ` → `d`), khoảng trắng → `-`, gộp `-` liên tiếp, bỏ `-` đầu / cuối, cắt theo độ dài tối đa.
- Trùng khi tự sinh → thêm hậu tố `-2`, `-3`; người dùng tự nhập mà trùng → báo lỗi. Unique ở DB, theo đúng phạm vi.
- Không trùng từ dành riêng của route (`new`, `edit`, `admin`, `api`).

### Đổi slug

Đổi slug làm link đã chia sẻ, đã được index chết. Chọn một cách cho cả dự án:

| Cách | URL | Đổi slug | Đánh đổi |
|---|---|---|---|
| Lịch sử slug | `/bai-viet/ten-moi` | Slug cũ lưu bảng lịch sử, 301 sang slug mới | Slug duy nhất trên cả bảng hiện tại lẫn lịch sử; lịch sử phình dần, cần dọn |
| Chỉ id | `/bai-viet/123` | Không ảnh hưởng | Đơn giản, luôn dùng được; URL kém thân thiện |
| Slug + id | `/bai-viet/123-ten-bai` | Lấy id từ vị trí cố định; slug sai → 301 sang slug đúng | Không cần lịch sử; URL lộ id |
| Slug + id + chữ ký | `/bai-viet/ten-bai-123-k3f9` | Kiểm chữ ký (băm slug + id + khoá bí mật) rồi lấy id; slug cũ vẫn hợp lệ chữ ký thì 301 | Đổi slug tự do, không lưu lịch sử; mỗi request thêm bước kiểm; đổi khoá bí mật làm chết mọi link |

- Mọi chuyển hướng là 301, đi thẳng tới URL cuối, không chuỗi nhiều bước.
- Đổi cả cấu trúc URL → giữ chuyển hướng từ URL cũ, theo dõi lượt truy cập vào URL cũ một thời gian rồi mới cân nhắc bỏ.

### Tốc độ trang

- Tự host font, icon; không tải CSS / font từ bên thứ ba (chặn hiển thị, phụ thuộc mạng ngoài).
- Bỏ font, độ đậm, ảnh, code, phần thư viện không dùng; icon dùng bộ SVG chỉ gồm icon cần.
- Nén ảnh, đúng kích thước hiển thị, định dạng AVIF / WebP.
- Giao diện công khai: màu, bố cục quen thuộc, dễ nhận ra hành động chính ([[Coding - Giao diện#Khung trang và token]]).

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Cách giữ link khi đổi slug | Slug + id | SEO cần URL sạch, ít đổi tên → lịch sử slug; trang nội bộ → chỉ id | Route, model |
| Thời gian giữ chuyển hướng URL cũ | Tới khi lượt truy cập vào URL cũ gần bằng 0, tối thiểu 1 năm | — | Cấu hình chuyển hướng |
| Font | Tự host, chỉ kiểu và độ đậm dùng tới | Font tiếng Nhật lớn → font hệ thống hoặc chia nhỏ theo ký tự dùng (subset) | Build giao diện |

## Bẫy

- Slug sinh từ tên có ký tự tiếng Nhật / emoji → bỏ dấu xong còn chuỗi rỗng; cần slug dự phòng (id).
- Sinh slug bằng "đếm rồi thêm hậu tố" mà không có unique ở DB → hai request cùng lúc tạo trùng.
- Lấy id từ slug + id bằng cách tách theo `-` từ đầu → slug chứa số bị đọc nhầm; đặt id ở vị trí cố định (đầu hoặc cuối).
- Trang slug sai trả 200 thay vì 301 → trang trùng nội dung trong kết quả tìm kiếm.

## Nguồn

- [Google Search Central — Redirects and Google Search](https://developers.google.com/search/docs/crawling-indexing/301-redirects)
- [Google Search Central — URL structure](https://developers.google.com/search/docs/crawling-indexing/url-structure)
- [web.dev — Best practices for fonts](https://web.dev/articles/font-best-practices)
