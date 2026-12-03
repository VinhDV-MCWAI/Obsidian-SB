---
chu_de: review-giao-dien-da-ngon-ngu-van-ban
cap_nhat: 2026-12-03
---
# Review giao diện - Đa ngôn ngữ và văn bản

## Mô tả

**Tác dụng:** giao diện đúng ở mọi ngôn ngữ dự án hỗ trợ: không còn chữ viết cứng, chữ dài không vỡ bố cục, ngày / số / tiền định dạng theo ngôn ngữ, chữ tiếng Nhật / tiếng Việt hiển thị và nhập đúng.

**Dùng khi:** thay đổi chạm tới chữ hiển thị, từ điển đa ngôn ngữ, hiển thị ngày / số / tiền, ô nhập chữ, font, sắp xếp theo chữ.

Nơi khác:

- Key dùng trong code có trong từ điển của mọi ngôn ngữ: [[Review danh mục - Hợp đồng và tương thích#Khớp hai đầu]].
- Lưu nguyên văn, chuẩn hoá toàn khổ / bán khổ để so sánh và tìm kiếm: [[Review đúng chức năng - Nhập liệu và trường hợp biên]].
- Lưu UTC, hiển thị theo múi giờ người dùng: [[Review đúng chức năng - Nhập liệu và trường hợp biên#Giá trị biên và dữ liệu rỗng]].

## Quy ước

- Mọi chữ người dùng thấy đi qua thư viện đa ngôn ngữ, kể cả thông báo lỗi, tiêu đề trang, `alt`, `aria-label`.
- Không ghép câu bằng cách nối chuỗi (`"Đã xoá " + n + " mục"`): thứ tự từ khác nhau giữa các ngôn ngữ. Dùng câu có tham số và quy tắc số nhiều của thư viện.

## Checklist

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Không có chữ viết cứng ngoài thư viện đa ngôn ngữ | Web, Extension | Tự động: eslint-plugin-i18next (`no-literal-string`), `@intlify/vue-i18n/no-raw-text` | Chắc chắn | Lúc gõ; CI | Template, component |
| Không ghép câu bằng nối chuỗi; số nhiều dùng quy tắc của thư viện (ICU MessageFormat…) | Web, Extension | AI review | Có căn cứ | Review AI | Câu có số / tên |
| Mọi ngôn ngữ: chữ dài hơn không vỡ bố cục (nút, menu, cột bảng) | Web, Extension | Kiểm thử thủ công ở ngôn ngữ dài nhất; test so ảnh theo ngôn ngữ | Chắc chắn khi có test so ảnh; không thì Cần người | Review PR | Chữ hiển thị, bố cục |
| Ngày, giờ, số, tiền định dạng theo ngôn ngữ (`Intl.DateTimeFormat`, `Intl.NumberFormat` hoặc hàm của thư viện), không tự ghép | Web, Extension, API | AI review | Có căn cứ | Review AI | Hiển thị ngày, số, tiền |
| Trang khai báo đúng ngôn ngữ (`<html lang>`), đổi theo ngôn ngữ đang chọn | Web | Tự động một phần: axe, Lighthouse | Cần xem cảnh báo | CI | Bố cục trang, đổi ngôn ngữ |
| Chữ tiếng Nhật xuống dòng đúng (không ngắt giữa ký tự cấm đầu / cuối dòng: `line-break: strict`), không bị cắt / chồng | Web, Extension | Kiểm thử thủ công | Cần người | Review PR | Đoạn chữ tiếng Nhật |
| Font có đủ ký tự (tiếng Nhật, dấu tiếng Việt); ký tự thiếu không hiện ô vuông | Web, Extension | Kiểm thử thủ công | Cần người | Review PR | Font, ngôn ngữ mới |
| Nhập bằng bộ gõ (IME tiếng Nhật, Telex): `Enter` để chọn chữ không gửi form, sự kiện gõ không chạy giữa lúc đang ghép chữ (`isComposing`) | Web, Extension | Kiểm thử thủ công với bộ gõ; AI review xử lý phím | Cần người | Review PR | Ô nhập có xử lý `Enter` / sự kiện gõ |
| Sắp xếp / so sánh chữ theo ngôn ngữ (`Intl.Collator`, collation của DB) khi hiển thị danh sách theo tên | Web, API, DB | AI review | Có căn cứ | Review AI | Sắp xếp theo tên |

## Bẫy

- Chỉ thử ở ngôn ngữ của người viết → ngôn ngữ dài hơn vỡ nút, câu nối chuỗi sai thứ tự.
- Bắt sự kiện `keydown` `Enter` để gửi → người gõ tiếng Nhật bấm `Enter` chọn chữ là form bị gửi.

## Công cụ

- eslint-plugin-i18next, `@intlify/eslint-plugin-vue-i18n`; công cụ kiểm key thiếu / thừa ở [[Review danh mục - Hợp đồng và tương thích#Công cụ]].
- API `Intl` của trình duyệt / Node.

## Nguồn

- [MDN — Intl](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl)
- [MDN — KeyboardEvent.isComposing](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/isComposing)
- [W3C — Requirements for Japanese Text Layout](https://www.w3.org/TR/jlreq/)
- [MDN — line-break](https://developer.mozilla.org/en-US/docs/Web/CSS/line-break)
