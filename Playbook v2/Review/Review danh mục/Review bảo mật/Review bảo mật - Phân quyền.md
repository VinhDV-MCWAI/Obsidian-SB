---
chu_de: review-bao-mat-phan-quyen
cap_nhat: 2026-12-03
---
# Review bảo mật - Phân quyền

## Mô tả

**Tác dụng:** người đã đăng nhập chỉ đọc / sửa được đúng dữ liệu và chức năng của mình, ở **mọi** đường vào. Đây là lỗi bảo mật hay gặp nhất (OWASP Top 10: Broken Access Control). Máy gần như không bắt được, nên phải soi kỹ.

**Dùng khi:** thêm / sửa API, hành động, route, màn hình quản trị, xuất / tải dữ liệu, middleware, cấu hình proxy / gateway.

## Quy ước

- Cấm mặc định, chỉ mở đúng việc. Mọi quyết định quyền nằm ở server; chặn ở giao diện chỉ để hiển thị.
- Nghĩ như người lạm dụng: gọi thẳng API không qua giao diện, đổi id, bỏ hoặc đảo thứ tự bước, gửi thêm trường.
- Có lỗi khi kiểm quyền thì từ chối (fail closed).

## Checklist

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Mỗi API / hành động mới hoặc bị sửa có kiểm đăng nhập và quyền ở server | API | AI review; test không quyền | Chắc chắn khi có test | CI | API, hành động mới |
| Quyền kiểm trên **bản ghi cụ thể**: đổi id trên URL / body không đọc, sửa được bản ghi của người khác (IDOR); thao tác hàng loạt kiểm **từng** bản ghi trong lô, không chỉ bản ghi đầu | API | Test với hai người dùng; AI review | Chắc chắn khi có test | CI | Route có id |
| Quyền theo chức năng: người dùng thường không gọi được API quản trị, kể cả khi biết URL | API | Test; AI review | Chắc chắn khi có test | CI | API quản trị |
| Chỉ nhận các trường được phép ghi; không gán hàng loạt từ request (`role`, `owner_id`, `price`…) | API | AI review; test gửi thêm trường | Có căn cứ | Review AI | API ghi |
| Phản hồi chỉ trả các trường người gọi được xem, không trả nguyên object | API | AI review; test so sánh trường trả về | Có căn cứ | Review AI | API đọc |
| Mọi lối ra của cùng dữ liệu đều kiểm quyền: danh sách, chi tiết, xuất file, tải về, tìm kiếm, API phụ, GraphQL theo từng trường | API | AI review: liệt kê mọi lối ra | Cần người | Review PR | Dữ liệu có quyền riêng |
| Route mới nằm sau middleware xác thực; không có đường vòng qua proxy / gateway / middleware (gọi thẳng cổng nội bộ, route đăng ký ngoài nhóm) | API, Hạ tầng | AI review: so danh sách route với nhóm middleware | Có căn cứ | Review AI | Route mới, cấu hình proxy |
| Không tin header client tự đặt được (`X-Forwarded-For`, `X-User-Id`…) trừ khi đến từ proxy tin cậy đã cấu hình | API, Hạ tầng | AI review | Có căn cứ | Review AI | Đọc header |
| Quyền bị thu hồi / đổi vai trò có hiệu lực ngay ở request tiếp theo, kể cả khi người dùng đang thao tác dở; không đợi phiên hết hạn | API, Web | Test; chưa có thì kiểm thử thủ công | Chắc chắn khi có test; không thì Cần người | CI / Review PR | Đổi vai trò, thu hồi quyền |
| Chặn route / ẩn nút ở client không thay cho kiểm ở server | Web, Extension | AI review | Có căn cứ | Review AI | Route, nút theo quyền |

## Bẫy

- Kiểm quyền ở màn chi tiết nhưng quên ở API xuất file / tìm kiếm → lộ dữ liệu qua lối phụ.
- Quyền lưu trong token có hạn dài → thu hồi quyền không có hiệu lực cho tới khi token hết hạn.

## Nguồn

- [OWASP Top 10:2025](https://owasp.org/Top10/2025/) (Broken Access Control)
- [OWASP API Security Top 10 — 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) (BOLA, BOPLA, BFLA)
- [OWASP — Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) (V8 Authorization)
