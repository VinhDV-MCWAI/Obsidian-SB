---
chu_de: review-dung-chuc-nang-nhap-lieu-truong-hop-bien
cap_nhat: 2026-12-03
---
# Review đúng chức năng - Nhập liệu và trường hợp biên

## Mô tả

**Tác dụng:** dữ liệu vào đúng quy tắc (bắt buộc, độ dài, định dạng, ký tự), và code đúng ở các giá trị biên, giá trị rỗng, dữ liệu lạ: số 0, số âm, số rất lớn, chuỗi rất dài, Unicode, ngày giờ, tiền, id không tồn tại, trang ngoài phạm vi.

**Dùng khi:** thêm / sửa ô nhập, tham số API, tham số URL (id, bộ lọc, trang), phép so sánh, tính toán, xử lý ngày giờ, tiền, tìm kiếm. Validate như một lớp bảo vệ: [[Review bảo mật - Đầu vào và đầu ra]].

## Quy ước

- Mỗi đầu vào có quy tắc rõ: bắt buộc / tuỳ chọn, kiểu, độ dài tối thiểu / tối đa, định dạng, danh sách giá trị cho phép. Server kiểm đủ; client kiểm để báo sớm.
- Dùng **phân vùng tương đương** và **giá trị biên** (ISTQB) để chọn ca: một giá trị trong mỗi vùng hợp lệ / không hợp lệ, cộng giá trị ngay tại và hai bên mỗi biên.
- Lưu nguyên văn người dùng nhập. Chuẩn hoá (cắt khoảng trắng, Unicode NFKC, chữ thường) dùng cho so sánh và tìm kiếm, không âm thầm đổi dữ liệu gốc.

## Checklist

### Nhập liệu

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Server kiểm đủ quy tắc mỗi trường: bắt buộc, kiểu, độ dài, định dạng, danh sách cho phép | API | Test đơn vị / tích hợp theo giá trị biên; AI review đối chiếu quy tắc | Chắc chắn khi có test | CI | Trường mới / quy tắc mới |
| Trường bắt buộc không nhận chuỗi chỉ có khoảng trắng | Web, API | Test; AI review | Chắc chắn khi có test | CI | Trường bắt buộc |
| Chuỗi rất dài: không có giới hạn thì vẫn phải có giới hạn của DB / request; giao diện không vỡ | Web, API | Test; kiểm thử thủ công cho giao diện | Chắc chắn khi có test | CI / Review PR | Trường chữ |
| Ký tự đặc biệt, Unicode, emoji, chữ toàn khổ / bán khổ (full-width / half-width), xuống dòng (`\n`, `\r`) được lưu và hiển thị đúng | Web, API | Test với bộ dữ liệu mẫu; kiểm thử thủ công | Chắc chắn khi có test | CI | Trường chữ, tìm kiếm |
| Số nhập đúng kiểu (nguyên / thực), nhận hoặc từ chối số toàn khổ theo quy tắc, không nhận chữ | Web, API | Test | Chắc chắn khi có test | CI | Trường số |
| Ngày không hợp lệ (30/02), sai định dạng, quá xa trong quá khứ / tương lai, ngày bắt đầu sau ngày kết thúc bị từ chối | Web, API | Test | Chắc chắn khi có test | CI | Trường ngày, khoảng ngày |
| Dán (paste) nội dung hợp lệ / không hợp lệ vào ô nhập được kiểm như gõ tay | Web | Kiểm thử thủ công | Cần người | Review PR | Ô nhập có định dạng riêng |
| Email, URL, webhook (Slack…) đúng định dạng; khi nghiệp vụ cần thì kiểm tồn tại / nhận được trước khi lưu | API, Bên thứ ba | AI review + test | Có căn cứ | Review AI | Trường email, URL, webhook |
| Tìm kiếm: ký tự `%` `_` của `LIKE` được escape; từ khoá rỗng / rất dài / chỉ có ký tự đặc biệt không lỗi | API, DB | Test; AI review | Chắc chắn khi có test | CI | Tìm kiếm |
| Kết quả tìm kiếm đúng quy ước của dự án: chuẩn hoá (toàn khổ / bán khổ, hoa / thường), từ đồng nghĩa, trường ưu tiên; kết hợp đúng với lọc, sắp xếp, phân trang | Web, API | Test; chưa có thì kiểm thử thủ công | Chắc chắn khi có test; không thì Cần người | CI / Review PR | Tìm kiếm |

### Giá trị biên và dữ liệu rỗng

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Điều kiện biên đúng: `<` / `<=`, phần tử đầu / cuối, lệch một (off-by-one), 0, số âm, giá trị tối đa | Mọi | Test giá trị biên; AI review | Chắc chắn khi có test | CI | Điều kiện, vòng lặp, giới hạn |
| Rỗng / `null` / `undefined` / thiếu trường / danh sách rỗng được xử lý | Mọi | Test; AI review | Chắc chắn khi có test | CI | Mọi thay đổi hành vi |
| Danh sách rỗng, một phần tử, rất nhiều phần tử; giá trị rất dài trong cột / thẻ | Web | Test; kiểm thử thủ công cho hiển thị | Cần người cho hiển thị | Review PR | Danh sách, bảng |
| Tham số URL / API: id không tồn tại → 404; id sai kiểu (chữ, số thực, số vượt giới hạn) → 400 / 404, không 500 | API, Web | Test | Chắc chắn khi có test | CI | Route có id, bộ lọc |
| Phân trang: trang ngoài phạm vi, trang âm, trang không phải số được xử lý đúng (cỡ trang tối đa: [[Review bảo mật - Chống lạm dụng]]) | API, Web | Test | Chắc chắn khi có test | CI | Danh sách có phân trang |
| So sánh đúng ý: lỏng / chặt, chuỗi số với số, số thực (`0.1 + 0.2`), số lớn vượt giới hạn kiểu | Mọi | AI review; lint (`eqeqeq`) | Có căn cứ | Review AI | Phép so sánh, tính toán |
| Ngày giờ: lưu UTC, hiển thị theo múi giờ người dùng; đúng ở ranh giới ngày / tháng / năm, năm nhuận, đổi giờ mùa hè | Mọi | Test với thời gian cố định; AI review | Có căn cứ | Review AI | Ngày giờ, lịch, báo cáo theo ngày |
| Tiền: không dùng số thực; làm tròn và đơn vị tiền theo quy ước dự án | Mọi | AI review | Có căn cứ | Review AI | Tính tiền, giá, thuế |

## Bẫy

- Máy dev và máy chủ khác múi giờ → lệch ngày ở ranh giới, test qua ở máy mà sai trên server.
- Chuẩn hoá đè lên dữ liệu gốc (đổi toàn khổ → bán khổ, cắt khoảng trắng giữa chuỗi) → mất thông tin người dùng nhập.

## Nguồn

- [ISTQB — Certified Tester Foundation Level v4.0](https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0) (phân vùng tương đương, giá trị biên)
- [OWASP — Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)
- [Unicode — Normalization Forms (UAX #15)](https://unicode.org/reports/tr15/)
