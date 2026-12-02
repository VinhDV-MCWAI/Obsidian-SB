---
chu_de: review-bao-mat
cap_nhat: 2026-12-02
---
# Review - Bảo mật

## Mô tả

**Tác dụng:** khi đọc diff, tìm chỗ người khác có thể đọc / sửa thứ không được phép, đưa dữ liệu độc vào chỗ nguy hiểm, lạm dụng hệ thống (spam, gọi dồn, vòng qua lớp bảo vệ), hoặc làm lộ bí mật / dữ liệu cá nhân.

**Dùng khi:** thay đổi chạm tới API, form, quyền, đăng nhập, upload, truy vấn, đầu ra HTML, cấu hình, log, thư viện, gọi URL ra ngoài ([[Review - Quy trình#Các mặt cần soi]]). Quét bí mật, lỗ hổng thư viện, lỗ hổng code là việc của máy ([[Playbook common - Các lớp kiểm tra#Danh mục kiểm tra]]); review không lặp lại việc đó.

## Quy ước

- Soi theo **đường đi của dữ liệu không tin cậy**:
  - **Vào từ** request, header, cookie, file, webhook, hàng đợi, dịch vụ ngoài.
  - **Qua** bước validate nào.
  - **Tới** chỗ nguy hiểm nào: DB, HTML, lệnh hệ thống, đường dẫn file, URL gọi ra, template, deserialize, log.
- Nghĩ như người lạm dụng: gọi thẳng API không qua giao diện, gọi lặp nhiều lần, đổi id, bỏ / đảo thứ tự bước, gửi thêm trường.
- Có lỗi thì từ chối (fail closed): lỗi khi kiểm quyền / kiểm token → không cho qua.

## Checklist

### Xác thực và quyền

- [ ] BE · Mỗi API / hành động mới hoặc bị sửa có kiểm đăng nhập và quyền ở server.
- [ ] BE · Quyền kiểm trên bản ghi cụ thể: đổi id trên URL / body không đọc, sửa được bản ghi của người khác.
- [ ] BE · Quyền theo chức năng: người dùng thường không gọi được API quản trị, kể cả khi biết URL.
- [ ] BE · Chỉ nhận các trường được phép ghi; không gán hàng loạt từ request (`role`, `owner_id`, `price`…).
- [ ] BE · Phản hồi chỉ trả các trường người gọi được xem, không trả nguyên object.
- [ ] BE · Đủ mọi lối ra của cùng dữ liệu đều kiểm quyền: danh sách, chi tiết, xuất file, tải về, tìm kiếm, API phụ.
- [ ] BE, DevOps · Route mới nằm sau middleware xác thực; không có đường vào vòng qua proxy / gateway / middleware (gọi thẳng cổng nội bộ, route đăng ký ngoài nhóm).
- [ ] BE, DevOps · Không tin header client tự đặt được (`X-Forwarded-For`, `X-User-Id`…) trừ khi đến từ proxy tin cậy đã cấu hình.
- [ ] BE · Token / phiên có hạn dùng; bị thu hồi khi đăng xuất, đổi mật khẩu; tài khoản bị khoá không vào được.
- [ ] FE · Chặn route ở client chỉ để hiển thị; mọi quyết định quyền thật nằm ở server.

### Đầu vào và chỗ nguy hiểm

- [ ] Đầu vào mới được validate ở biên: kiểu, độ dài, định dạng, danh sách giá trị cho phép.
- [ ] BE · Truy vấn dùng tham số / binding, không ghép chuỗi. Tên cột, chiều sắp xếp lấy từ danh sách cho phép.
- [ ] BE · Đầu vào không đi vào lệnh hệ thống, `eval`, template dựng động, deserialize object.
- [ ] BE · Đường dẫn file tạo từ đầu vào bị giới hạn trong thư mục cho phép (chặn `../`).
- [ ] FE · Đầu ra HTML được escape. HTML người dùng nhập được lọc theo danh sách cho phép trước khi đưa vào `innerHTML` / `dangerouslySetInnerHTML` / `v-html`.
- [ ] Redirect theo tham số chỉ tới đích trong danh sách cho phép.
- [ ] BE · Gọi URL do người dùng đưa (webhook, tải ảnh từ link) chặn địa chỉ nội bộ và địa chỉ metadata của cloud.
- [ ] Form dùng cookie có chống giả mạo request (CSRF). Cookie phiên có `HttpOnly`, `Secure`, `SameSite`.
- [ ] BE · File tải lên: kiểm loại theo nội dung, giới hạn dung lượng, đổi tên khi lưu, không lưu ở nơi chạy được code.

### Chống lạm dụng

- [ ] BE · Hành động dễ bị lạm dụng có rate limit theo người dùng và IP: đăng nhập, đăng ký, quên mật khẩu, gửi mail / SMS, API tốn tài nguyên.
- [ ] BE · Rate limit không chặn nhầm người dùng thật: giới hạn hợp lý; nhiều người dùng chung IP (văn phòng); trả `429` kèm `Retry-After`; thông báo rõ cho người dùng.
- [ ] BE · Có giới hạn kích thước: body request, file, số phần tử, `page size` tối đa, độ sâu JSON / GraphQL.
- [ ] BE · Luồng nghiệp vụ nhạy cảm (mua, đặt chỗ, mã giảm giá, bình chọn, mời bạn) chống chạy tự động / lặp: khoá idempotency, giới hạn số lần, captcha khi cần.
- [ ] BE · Xử lý nặng theo tham số người dùng có thời hạn và giới hạn (khoảng ngày rất dài, regex do người dùng nhập).
- [ ] BE · Phản hồi không giúp dò tài khoản: đăng nhập sai, quên mật khẩu trả cùng một thông báo.

### Bí mật và dữ liệu nhạy cảm

- [ ] FE · Không có bí mật trong biến môi trường đưa vào bundle (`NEXT_PUBLIC_*`, `VITE_*`…): mọi thứ ở đó ai cũng đọc được.
- [ ] Log, thông báo lỗi, phản hồi không lộ mật khẩu, token, dữ liệu cá nhân, stack trace, câu truy vấn.
- [ ] BE · Mật khẩu băm bằng thuật toán chậm (argon2id, bcrypt); không tự viết mã hoá.
- [ ] FE · Token / dữ liệu nhạy cảm không lưu ở `localStorage`.

### Cấu hình và thư viện

- [ ] CORS, header bảo mật (CSP, HSTS), chế độ debug không bị nới ra ngoài phạm vi việc.
- [ ] Thư viện mới: đang được duy trì, đúng tên gói (không phải gói tên gần giống), cảnh báo lỗ hổng của máy đã xử lý ([[Git - Cập nhật dependency tự động]]).
- [ ] BE, DevOps · Gọi ra ngoài qua HTTPS, kiểm chứng chỉ; không tắt kiểm chứng chỉ để "chạy được".

## Bẫy

- Chỉ validate ở FE → gọi thẳng API là qua.
- Rate limit theo `X-Forwarded-For` client gửi lên → đổi header là vượt.

## Công cụ

- Máy (không lặp ở review): gitleaks, CodeQL, Dependabot, SonarQube ([[Playbook common - Các lớp kiểm tra#Danh mục kiểm tra]]).
- Claude Code `/security-review`: góp ý thêm, không thay checklist.

## Nguồn

- [OWASP Top 10:2025](https://owasp.org/Top10/2025/)
- [OWASP API Security Top 10 — 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)
