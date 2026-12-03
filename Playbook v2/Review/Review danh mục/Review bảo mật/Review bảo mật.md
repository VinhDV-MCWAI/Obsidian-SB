---
loai: ban-do
cap_nhat: 2026-12-03
---
# Review bảo mật

Nhóm Bảo mật: chỉ đúng người vào được và chỉ làm được đúng việc của mình; dữ liệu không tin cậy không thành lệnh; file, bí mật, cấu hình, thư viện an toàn; hệ thống không bị lạm dụng. Theo các chương của OWASP ASVS. Máy quét (bí mật, thư viện, SAST) lo phần chắc chắn; review soi phần máy không biết.

| File | Làm gì |
|---|---|
| [[Review bảo mật - Xác thực và phiên]] | Băm mật khẩu, đổi mã phiên, hạn / thu hồi phiên và token, JWT, cookie, CSRF, không lộ tài khoản có tồn tại, link đặt lại mật khẩu, OAuth / OIDC |
| [[Review bảo mật - Phân quyền]] | Kiểm quyền mỗi API, theo bản ghi (IDOR, từng bản ghi trong lô), theo chức năng, trường được ghi / được trả, mọi lối ra của dữ liệu, đường vòng qua gateway, header giả, thu hồi quyền |
| [[Review bảo mật - Đầu vào và đầu ra]] | Đường đi của dữ liệu không tin cậy; validate ở server, SQL / lệnh hệ thống / template / deserialize, XSS, open redirect, SSRF, header / log injection |
| [[Review bảo mật - File và upload]] | Loại file theo nội dung, giới hạn dung lượng, đổi tên khi lưu, đường dẫn, zip slip / zip bomb, quét virus, link tải tạm, trả file người dùng, tên file lạ |
| [[Review bảo mật - Chống lạm dụng]] | Rate limit (đăng nhập, mã xác thực, spam), không chặn nhầm, giới hạn kích thước / cỡ trang, luồng nghiệp vụ nhạy cảm, xử lý nặng |
| [[Review bảo mật - Bí mật, cấu hình và thư viện]] | Bí mật trong code / bundle / log, `localStorage`, dữ liệu cá nhân; CORS, header bảo mật, debug, HTTPS; lỗ hổng thư viện, gói mới, lockfile |
