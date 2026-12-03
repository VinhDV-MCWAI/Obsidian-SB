---
chu_de: coding-validate
cap_nhat: 2026-12-04
---
# Coding - Validate

## Mô tả

**Tác dụng:** mỗi loại trường có một bộ luật dựng sẵn, dùng lại ở mọi form và API; dữ liệu sai bị chặn ở server với thông báo đúng trường, không làm sập xử lý.

**Dùng khi:** thêm trường nhập, tham số API, bộ lọc danh sách; dựng luật validate dùng chung cho dự án. Ca kiểm và mục review ở [[Test - Ca kiểm cho một việc]], [[Review đúng chức năng - Nhập liệu và trường hợp biên]], [[Review bảo mật - Đầu vào và đầu ra]].

## Quy ước

### Nguyên tắc

1. **Server là cổng cuối**: kiểm lại toàn bộ, kể cả khi gọi API thẳng không qua giao diện. Giao diện kiểm để người dùng sửa nhanh.
2. **Chuẩn hoá trước, kiểm sau** ([[#Chuẩn hoá]]).
3. Chỉ nhận trường cho phép; không gán thẳng request vào model.
4. Kiểm kiểu trước mọi xử lý: mảng thay chuỗi, số quá lớn → 422, không 500.
5. Kiểm rẻ trước (bắt buộc, kiểu, độ dài, định dạng), kiểm cần DB / mạng (trùng, tồn tại, MX) sau.
6. Mỗi lỗi một mã thông báo riêng (`validation.max`, `user.email_taken`), không gộp "không hợp lệ".
7. Giới hạn là hằng số dùng chung FE / BE ([[Coding - Dùng chung giữa FE và BE#Hằng số và enum]]); cột DB ≥ giới hạn.

| Kiểm | Giao diện | Server |
|---|---|---|
| Bắt buộc, kiểu, độ dài, định dạng, trong danh sách | ✔ | ✔ |
| So nhiều trường (nhập lại mật khẩu, từ ngày ≤ đến ngày) | ✔ | ✔ |
| Trùng / tồn tại trong DB | Tuỳ, chỉ để tiện | ✔ |
| Qua dịch vụ ngoài (MX, mã số thuế) | — | ✔ |
| Quyền với giá trị (id có thuộc người này không) | — | ✔ |

### Chuẩn hoá

- Bỏ khoảng trắng đầu / cuối; chuỗi chỉ có khoảng trắng là rỗng. **Trừ mật khẩu**: không trim, không đổi hoa thường.
- Unicode **NFC** cho mọi chuỗi: `ệ` có hai cách mã hoá, không chuẩn hoá thì so trùng, tìm kiếm sai.
- Dữ liệu tiếng Nhật / có full-width: **NFKC** cho mã, số, email, số điện thoại (`０１２３` → `0123`, `ｱ` → `ア`). NFKC không đổi hiragana ↔ katakana; đổi cách viết làm đổi dữ liệu gốc → chỉ dùng ở cột tìm kiếm ([[Coding giải pháp - Tìm kiếm]]).
- Email, mã, tên miền: chữ thường.
- Lưu dạng đã chuẩn hoá; so trùng trên dạng đã chuẩn hoá.

### Theo loại trường

| Loại | Luật |
|---|---|
| Chữ ngắn (tên, tiêu đề) | Độ dài theo **ký tự**; không ký tự điều khiển, xuống dòng; không cấm chữ có dấu, `'`, `-` trong tên người; trùng thì theo phạm vi, không phân biệt hoa thường |
| Chữ dài (mô tả, ghi chú) | Luôn có giới hạn tối đa, kể cả khi yêu cầu nói "không giới hạn"; giữ xuống dòng; hiển thị bằng escape |
| HTML / Markdown từ trình soạn thảo | Lọc ở server theo **danh sách cho phép** bằng thư viện ([[#Thiết lập]]), không tự viết regex; chặn `javascript:`, `on*=`; giới hạn dung lượng, số ảnh; ảnh base64 đổi thành file |
| Email | Cú pháp bằng hàm có sẵn; tối đa 254 ký tự; trùng không phân biệt hoa thường; khi sửa bỏ qua chính bản ghi; kiểm MX là luật riêng, thông báo riêng ([[#Kiểm địa chỉ ngoài]]) |
| Mật khẩu | Tối thiểu 15 khi mật khẩu là lớp xác thực duy nhất, 8 khi có lớp thứ hai (NIST); tối đa 64; nhận mọi ký tự kể cả Unicode; chặn mật khẩu phổ biến / đã lộ thay cho luật "phải có chữ hoa, số, ký tự đặc biệt"; không chứa email; cho dán. Băm, phiên, đặt lại: [[Coding giải pháp - Đăng nhập, phiên và phân quyền]] |
| Số | Nguyên hay thập phân; min / max nghiệp vụ **và** giới hạn kiểu DB; âm, 0 có hợp lệ không; số chữ số thập phân; chặn `NaN`, `Infinity`, `1e308`; server nhận số thuần, không dấu phân cách |
| Tiền | Như số; tính lại ở server, không tin số giao diện gửi; làm tròn ở bước nào ghi rõ |
| Ngày giờ | Nhận đúng một dạng ISO 8601; parse chặt (chặn `2025-02-30`); giới hạn xa quá khứ / tương lai; khoảng: bắt đầu ≤ kết thúc, độ dài tối đa; "hôm nay" so theo giờ server và ghi rõ múi giờ của ai |
| Số điện thoại | Bỏ khoảng trắng, `-`, `.`, `()`; lưu E.164 (`+84912345678`) bằng thư viện, không tự viết regex |
| URL | Chỉ `http` / `https`; tối đa ~2.000 ký tự; server tự gọi tới URL thì chặn địa chỉ nội bộ, kiểm cả sau chuyển hướng ([[Review bảo mật - Đầu vào và đầu ra]]) |
| Slug, mã | Ký tự cho phép (`a-z 0-9 -`, `A-Z 0-9 _ -`); không trùng từ dành riêng của route (`new`, `edit`, `admin`, `api`); sinh và đổi slug: [[Coding giải pháp - URL và SEO]] |
| Lựa chọn (enum) | Giá trị trong tập cho phép ở server; lựa chọn phụ thuộc (tỉnh → huyện) con thuộc đúng cha; lựa chọn ngừng dùng: bản ghi cũ vẫn hiển thị, bản ghi mới không chọn được |
| ID | Sai dạng → 404 / 422; không tồn tại hoặc đã xoá mềm → 404 câu chung; **thuộc quyền** người dùng; khoá ngoại đang hoạt động; không tự tham chiếu (cha là chính nó / con của nó) |
| Danh sách id, thao tác hàng loạt | Là mảng, đúng kiểu từng phần tử; số phần tử tối đa; bỏ trùng; kiểm tồn tại + quyền bằng **một truy vấn**; ghi rõ một phần lỗi thì huỷ hết hay báo từng dòng |
| File | [[Coding giải pháp - Upload và kho file]] |

### Tham số danh sách

Một luật dùng chung cho mọi API danh sách:

| Tham số | Luật |
|---|---|
| `page` | Số nguyên ≥ 1; vượt số trang → danh sách rỗng + `meta` đúng |
| `per_page` | Mặc định 20, tối đa 100; không có API "lấy tất cả" không giới hạn |
| `sort_by`, `sort_order` | `sort_by` trong danh sách cột cho phép, không đưa thẳng vào SQL; `sort_order` chỉ `asc` / `desc`; luôn thêm `id` làm khoá phụ để phân trang không lặp / sót |
| `q` (từ khoá) | Trim; tối đa ~200 ký tự; rỗng = không lọc; escape `%`, `_` của `LIKE` |
| Bộ lọc | Mỗi bộ lọc theo luật loại trường của nó; lọc theo id kiểm quyền; tham số lạ bỏ qua |

### Kiểm địa chỉ ngoài

Khi nghiệp vụ cần địa chỉ **dùng được**, không chỉ đúng định dạng:

| Địa chỉ | Làm | Không làm |
|---|---|---|
| Email người dùng nhập | Kiểm tên miền có MX (tắt được bằng cấu hình, tắt ở test); xác minh sở hữu bằng link / mã khi đăng ký công khai, khi đổi email | Hỏi thẳng máy chủ thư (SMTP `RCPT`) xem hộp thư có tồn tại: hay bị chặn, sai với tên miền nhận mọi địa chỉ |
| Email gửi đi (`From`) | Thuộc tên miền đã cấu hình SPF / DKIM, kiểm một lần khi cấu hình | — |
| Webhook (Slack…) | Kiểm host đúng của dịch vụ (`hooks.slack.com`); nút "Gửi thử" gửi một tin, báo lỗi nếu dịch vụ từ chối | Tự gửi tin thử mỗi lần lưu khi người dùng chưa bấm |

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Chuẩn hoá Unicode | NFC | Có dữ liệu tiếng Nhật / full-width → NFKC cho mã, số, email, điện thoại | Luật validate dùng chung |
| Email chữ thường | Cả chuỗi | Hệ thống cần giữ phần trước `@` nguyên văn → chỉ tên miền | Luật validate, unique index |
| Kiểm MX | Bật ở production, tắt ở test | Form nội bộ, nhập hàng loạt → tắt | Cấu hình |
| Mật khẩu | Tối thiểu 15 khi mật khẩu là lớp xác thực duy nhất, 8 khi có lớp thứ hai (NIST SP 800-63B-4); tối đa 64; chặn mật khẩu đã lộ | Nhóm chấp nhận lệch NIST vì trải nghiệm → 8 cho mọi tài khoản, ghi lý do | Hằng số |
| `page` sai | Về 1 | Nhóm muốn báo lỗi rõ → 422 | Luật tham số danh sách |
| `per_page` tối đa | 100 | Xuất dữ liệu → dùng việc nền, không nới giới hạn | Hằng số |
| Đếm độ dài | Theo điểm mã Unicode (code point) | Cần khớp đúng số ký tự người thấy (emoji ghép) → theo grapheme | Luật validate FE + BE |

## Thiết lập

Thư viện cho luật hay dùng; tên API theo tài liệu chính thức, **chưa chạy thử** trên dự án thật.

| Việc | PHP / Laravel | Python | JS / TS |
|---|---|---|---|
| Khung validate | Form Request, `Validator` | pydantic; serializer DRF | zod |
| Email + MX | `email:rfc,dns` | `email-validator` (`check_deliverability`) | `z.email()` (zod 4); MX kiểm ở server bằng `dns.promises.resolveMx` |
| Mật khẩu đã lộ | `Password::min(15)->uncompromised()` | `CommonPasswordValidator` (Django) | Gọi API k-anonymity của Have I Been Pwned |
| Chuẩn hoá Unicode | `Normalizer::normalize($s, Normalizer::FORM_C)` (ext `intl`) | `unicodedata.normalize('NFC', s)` | `s.normalize('NFC')` |
| Số điện thoại | giggsey/libphonenumber-for-php | phonenumbers | libphonenumber-js |
| Lọc HTML | symfony/html-sanitizer, HTML Purifier | nh3 | DOMPurify |

## Bẫy

- Giới hạn ở giao diện và server khác nhau (mật khẩu 6 và 8) → qua được form nhưng server từ chối. Lấy cùng một hằng số.
- Đếm độ dài khác nhau: JS `'😀'.length` là 2, PHP `mb_strlen` và Python `len` là 1 → giao diện báo vượt mà server nhận. Đếm cùng một cách.
- Server đọc ngày sai định dạng (dd/mm thành mm/dd): ngày > 12 báo lỗi, ngày ≤ 12 lọc sai **không báo**. Test với ngày > 12.
- Ô số của trình duyệt vẫn cho gõ `e`, `-`, `+`; số > 2^53 mất chính xác khi qua JSON → id / số lớn gửi dạng chuỗi.
- Báo "email đã tồn tại" / "mật khẩu sai" vs "email không tồn tại" ở trang công khai → lộ ai có tài khoản. Dùng câu chung.
- Gộp kiểm cú pháp và kiểm MX một thông báo → người dùng không biết là gõ sai tên miền.
- bcrypt chỉ dùng 72 byte đầu: 64 ký tự có dấu / emoji có thể vượt 72 byte → phần sau bị bỏ qua. Băm bằng argon2id, hoặc giới hạn mật khẩu theo byte.

## Nguồn

- [OWASP — Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)
- [NIST SP 800-63B — mật khẩu](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [Unicode UAX #15 — Normalization Forms](https://unicode.org/reports/tr15/)
- [Laravel — Validation](https://laravel.com/docs/validation)
- [zod](https://zod.dev/)
- [libphonenumber](https://github.com/google/libphonenumber)
