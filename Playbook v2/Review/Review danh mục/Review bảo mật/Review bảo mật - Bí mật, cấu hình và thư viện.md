---
chu_de: review-bao-mat-bi-mat-cau-hinh-thu-vien
cap_nhat: 2026-12-03
---
# Review bảo mật - Bí mật, cấu hình và thư viện

## Mô tả

**Tác dụng:** bí mật và dữ liệu nhạy cảm không bị lộ qua code, bundle, log, phản hồi, bộ nhớ trình duyệt. Cấu hình bảo mật (CORS, header, debug, HTTPS) không bị nới. Thư viện đưa vào không mang lỗ hổng hoặc mã độc. Phần lớn có máy quét; review soi phần máy không biết.

**Dùng khi:** thay đổi chạm tới biến môi trường, log, thông báo lỗi, lưu ở trình duyệt, cấu hình server / CORS / header, thêm / nâng thư viện. Quy định không commit bí mật và cách xử lý khi lộ: [[Git - Bảo mật và lộ bí mật]].

## Quy ước

- Máy quét (không lặp ở review): quét bí mật (gitleaks, GitHub secret scanning), lỗ hổng thư viện (Dependabot, `npm audit`, `composer audit`, `pip-audit`), lỗ hổng code (CodeQL). Review chỉ phân loại cảnh báo của chúng và soi điều máy không biết.
- Quét động (DAST, ví dụ ZAP baseline) chạy định kỳ hoặc trên staging để kiểm header, cookie, cấu hình thật.

## Checklist

### Bí mật và dữ liệu nhạy cảm

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Không có bí mật trong code / commit | Mọi | Tự động: gitleaks, GitHub secret scanning | Chắc chắn | Commit; CI | Mọi commit |
| Không có bí mật trong biến môi trường được đưa vào bundle (`NEXT_PUBLIC_*`, `VITE_*`…): mọi thứ ở đó ai cũng đọc được | Web, Extension | AI review | Có căn cứ | Review AI | Biến môi trường phía client |
| Log, thông báo lỗi, phản hồi không lộ mật khẩu, token, dữ liệu cá nhân, stack trace, câu truy vấn | Mọi | AI review | Có căn cứ | Review AI | Log, xử lý lỗi, phản hồi |
| Token / dữ liệu nhạy cảm không lưu ở `localStorage` | Web, Extension | AI review | Có căn cứ | Review AI | Lưu ở trình duyệt |
| Dữ liệu cá nhân mới có lý do thu thập, thời hạn lưu, cách xoá theo yêu cầu của dự án | API, DB | Review thủ công | Cần người | Review PR | Trường dữ liệu cá nhân mới |

### Cấu hình

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| CORS không nới ra ngoài phạm vi việc (không `*` kèm cookie; origin theo danh sách) | API | AI review | Có căn cứ | Review AI | Cấu hình CORS |
| Header bảo mật (CSP, HSTS, `X-Content-Type-Options`, chống nhúng khung) có và không bị nới | Web, API | DAST (ZAP baseline); AI review cấu hình | Cần xem cảnh báo | Định kỳ; Review AI | Cấu hình server, CSP |
| Chế độ debug / trang lỗi chi tiết tắt ở production | Mọi | AI review cấu hình theo môi trường | Có căn cứ | Review AI | Cấu hình môi trường |
| Gọi ra ngoài qua HTTPS, có kiểm chứng chỉ; không tắt kiểm chứng chỉ để "chạy được" | API, Service, Bên thứ ba | Công cụ hỗ trợ: CodeQL; AI review | Cần xem cảnh báo | Review AI | Gọi dịch vụ ngoài |

### Thư viện

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Không có thư viện mang lỗ hổng đã biết; cảnh báo đã xử lý hoặc ghi lý do chấp nhận | Mọi | Công cụ hỗ trợ: Dependabot alerts, `npm audit`, `composer audit`, `pip-audit` | Cần xem cảnh báo | CI; Định kỳ | Thêm / nâng thư viện |
| Thư viện mới còn được duy trì, đúng tên gói (không phải gói tên gần giống), số người dùng / nguồn đáng tin | Mọi | AI review + người quyết | Cần người | Review PR | Thêm thư viện |
| Lockfile được commit, khớp file khai báo, sinh bằng đúng trình quản lý gói của dự án; CI cài theo lockfile (`npm ci` báo lỗi khi lockfile lệch khai báo; `composer install`) | Mọi | Tự động: lệnh cài theo lockfile trong CI | Chắc chắn | CI | Lockfile, file khai báo thư viện, workflow |

## Bẫy

- Đặt bí mật vào biến có tiền tố public của framework "để chạy được ở client" → bí mật nằm trong bundle ai cũng tải được.
- Bỏ qua cảnh báo `npm audit` vì "chỉ là dev dependency" mà không kiểm nó có chạy trong build production không.

## Công cụ

- gitleaks, GitHub secret scanning + push protection, Dependabot, CodeQL ([[Git - Bảo mật và lộ bí mật]], [[Git - Cập nhật dependency tự động]]).
- Semgrep (SAST thay / bổ sung CodeQL), SonarQube / SonarCloud (quét chất lượng kèm bảo mật, [[Review nền tảng - Lớp tích hợp]]), ZAP baseline (`zaproxy/action-baseline`) cho DAST.
- Claude Code `/security-review` (chỉ góp ý thêm: [[Review quy trình - Các bước review#Bước 4. Tầng AI]]).

## Nguồn

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) (V13 Configuration, V14 Data Protection, V15 Secure Coding and Architecture)
- [OWASP — Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- [OWASP — HTTP Headers Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html)
- [ZAP — Baseline Scan](https://www.zaproxy.org/docs/docker/baseline-scan/)
