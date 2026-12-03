---
chu_de: review-bao-mat-xac-thuc-phien
cap_nhat: 2026-12-03
---
# Review bảo mật - Xác thực và phiên

## Mô tả

**Tác dụng:** chỉ đúng người vào được; phiên / token có hạn và bị thu hồi đúng lúc; cookie phiên an toàn; phản hồi đăng nhập không giúp kẻ xấu dò tài khoản. Tương ứng chương xác thực, quản lý phiên, token của OWASP ASVS.

**Dùng khi:** thay đổi chạm tới đăng nhập, đăng ký, quên / đổi mật khẩu, đăng xuất, token, cookie, đăng nhập bằng bên thứ ba (OAuth / OIDC).

## Quy ước

- Dùng thư viện / dịch vụ xác thực có sẵn của framework, không tự viết thuật toán băm, tạo token, kiểm chữ ký.
- Có lỗi khi kiểm token / phiên thì từ chối (fail closed).

## Checklist

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Mật khẩu băm bằng thuật toán chậm (argon2id, bcrypt); không tự viết mã hoá | API | AI review; SAST (CodeQL) báo thuật toán yếu | Có căn cứ | Review AI | Lưu / kiểm mật khẩu |
| Đổi mã phiên sau khi đăng nhập (chống cố định phiên) | API, Web | AI review: framework làm sẵn hay không | Có căn cứ | Review AI | Luồng đăng nhập |
| Phiên / token có hạn dùng; bị thu hồi khi đăng xuất, đổi mật khẩu; tài khoản bị khoá / vô hiệu không dùng tiếp được | API | Test; AI review | Chắc chắn khi có test | CI | Đăng xuất, đổi mật khẩu, khoá tài khoản |
| Token tự chứa (JWT): kiểm chữ ký, thuật toán cố định (không nhận `none`), kiểm hạn, người phát hành, người nhận | API | AI review | Có căn cứ | Review AI | Kiểm token |
| Cookie phiên có `HttpOnly`, `Secure`, `SameSite` | Web, API | Test; DAST (ZAP) | Chắc chắn khi có test | CI / Định kỳ | Cấu hình cookie |
| Form dùng cookie có chống giả mạo request (CSRF) | Web, API | Test; AI review | Chắc chắn khi có test | CI | Form, API dùng cookie |
| Đăng nhập sai, quên mật khẩu trả cùng thông báo và thời gian tương tự cho tài khoản có / không tồn tại | API | Test; AI review | Chắc chắn khi có test | CI | Đăng nhập, quên mật khẩu, đăng ký |
| Link đặt lại mật khẩu / xác minh: ngẫu nhiên đủ dài, dùng một lần, có hạn | API | AI review | Có căn cứ | Review AI | Đặt lại mật khẩu, xác minh email |
| OAuth / OIDC: kiểm `state` (và `nonce` nếu OIDC), dùng PKCE, redirect URI khớp chính xác danh sách đã đăng ký | API, Web | AI review | Có căn cứ | Review AI | Đăng nhập bằng bên thứ ba |

Giới hạn số lần thử đăng nhập / mã xác thực: [[Review bảo mật - Chống lạm dụng]].

## Bẫy

- Chỉ xoá token ở client khi đăng xuất, server vẫn nhận token cũ cho tới khi hết hạn.
- Thông báo "email không tồn tại" ở quên mật khẩu → dò được danh sách người dùng.

## Nguồn

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) (V6 Authentication, V7 Session Management, V9 Self-contained Tokens, V10 OAuth and OIDC)
- [OWASP — Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP — Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [OWASP — Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [OWASP — CSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
