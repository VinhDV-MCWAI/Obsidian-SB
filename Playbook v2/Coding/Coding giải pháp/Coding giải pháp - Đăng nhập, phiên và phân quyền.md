---
chu_de: coding-giai-phap-dang-nhap-phan-quyen
cap_nhat: 2026-12-04
---
# Coding giải pháp - Đăng nhập, phiên và phân quyền

## Mô tả

**Tác dụng:** đăng nhập dùng phần có sẵn của nền tảng, thu hồi được ngay; quyền kiểm ở server theo chức năng **và** theo dữ liệu; giao diện chỉ ẩn những gì server sẽ từ chối.

**Dùng khi:** dựng đăng nhập, vai trò cho dự án mới; thêm API, màn hình cần quyền. Thư viện chọn theo [[Coding - Chia lớp và phần dùng chung#Dùng thư viện có sẵn]]. Review soi ở [[Review bảo mật - Xác thực và phiên]], [[Review bảo mật - Phân quyền]], [[Review bảo mật - Chống lạm dụng]].

## Quy ước

### Cách đăng nhập

| Loại client | Cách |
|---|---|
| Web cùng tên miền | **Phiên phía server + cookie** (`HttpOnly`, `Secure`, `SameSite`) + mã CSRF |
| App điện thoại, công cụ dòng lệnh, máy gọi máy | Token API có phạm vi quyền, hạn dùng, thu hồi được |
| Đăng nhập bằng tài khoản bên khác | OAuth / OIDC qua thư viện; quyết định riêng |

Web không dùng token tự viết (truy cập ngắn + làm mới): khoá tài khoản / đổi quyền không có hiệu lực tới khi token hết hạn, nhiều tab tranh nhau làm mới, lộ kho token là dùng được ngay. Phiên server chậm hơn một lần đọc kho phiên, đổi lại thu hồi được ở request kế tiếp.

### Đăng nhập và phiên

- Sai tên, sai mật khẩu, tài khoản bị khoá → **cùng một** lỗi 401, cùng một câu.
- Khoá tạm khi sai nhiều lần, đếm trong cache, hai bộ đếm: theo *tên đăng nhập + IP* (5 lần → khoá 15 phút, đăng nhập đúng thì xoá) và theo *IP* (30 lần với bất kỳ tên nào → chặn thử hàng loạt). Không khoá vĩnh viễn: bị dùng để khoá người khác.
- Đổi mã phiên sau đăng nhập. Mỗi thiết bị một phiên; màn hình "thiết bị đang đăng nhập" để đăng xuất từ xa. "Ghi nhớ đăng nhập" có hạn (30 ngày), riêng từng thiết bị.
- Đổi / đặt lại mật khẩu → đăng xuất mọi phiên khác, gửi thông báo.
- Mỗi request kiểm lại tài khoản còn hoạt động và quyền hiện tại. Cache thông tin này chỉ khi tải DB thật sự cao, và xoá cache khi tài khoản bị sửa / khoá.
- Ghi nhật ký đăng nhập, đăng xuất, đăng nhập sai ([[Coding giải pháp - Xoá, thùng rác và nhật ký thay đổi#Nhật ký thay đổi]]).
- Mỗi người một tài khoản; không dùng chung tài khoản.

### Phân quyền

- **Mỗi API một quyền**, tên trùng tên route `<chức năng>.<việc>` (`article.list`, `article.store`) → không duy trì hai danh sách.
- Quyền gom vào vai trò, vai trò gán cho người; nhiều vai trò → quyền là phần gộp. Vai trò lưu trong DB, thêm vai trò không sửa code.
- Một lớp cắt ngang kiểm quyền theo tên route; API mới **mặc định cần quyền**. API luôn được phép cho người đã đăng nhập (thông tin của chính mình) liệt kê rõ.
- **Quyền theo dữ liệu** (chủ sở hữu, phòng ban, thư mục khoá) là lớp thứ hai, kiểm trong truy vấn qua phạm vi chung, áp cho **mọi** lối đọc: danh sách, chi tiết, tìm kiếm, xuất file, thống kê.
- Vai trò có sẵn: **Chủ** (luôn toàn quyền, kể cả API mới) và **Chỉ xem** (mọi quyền đọc); không đổi tên, không xoá, không sửa quyền của Chủ. Luôn còn ít nhất một Chủ đang hoạt động; không tự bỏ vai trò Chủ của mình.
- Không xoá vai trò đang có người giữ (hoặc hỏi chuyển sang vai trò khác). Đổi vai trò / quyền có hiệu lực ở request kế tiếp, ghi nhật ký kèm danh sách quyền trước / sau.

### Giao diện

- API "tôi là ai" trả kèm danh sách quyền → ẩn menu, nút không có quyền; nhóm menu rỗng thì ẩn cả nhóm.
- Form vai trò là **ma trận quyền**: mỗi hàng một chức năng, cột Xem / Thêm / Sửa / Xoá / Khác; tick được cả hàng.
- 401 → trang đăng nhập, giữ đường dẫn quay lại. 403 → "không có quyền", **không** đi làm mới phiên.
- Đồng bộ đăng nhập / đăng xuất giữa các tab bằng `BroadcastChannel` hoặc sự kiện `storage`.

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Đăng nhập web | Phiên server + cookie | Front-end khác tên miền gốc với API → token trong cookie `HttpOnly` qua cùng tên miền gốc, hoặc token API có thu hồi | Cấu hình auth |
| Lớp xác thực thứ hai | Bật cho Chủ / quản trị | Ứng dụng công khai có dữ liệu nhạy cảm → mọi người | Cấu hình auth |
| Khoá khi sai nhiều lần | 5 lần / tên + IP / 15 phút; 30 lần / IP | Nhiều người dùng chung IP (văn phòng) → nới bộ đếm IP | Cấu hình rate limit |
| Hạn ghi nhớ đăng nhập | 30 ngày | Dữ liệu nhạy cảm → tắt | Cấu hình auth |
| Mô hình quyền | Vai trò + quyền theo route, lưu DB | Quyền rất ít, cố định → vai trò viết trong code (enum) | Model, seeder |

## Thiết lập

| Việc | Laravel | Django | Node |
|---|---|---|---|
| Khoá khi sai nhiều lần | Fortify (`limiters.login`), `RateLimiter` | django-axes | `rate-limiter-flexible` |
| Quyền theo route + vai trò | spatie/laravel-permission; middleware kiểm `can:<tên route>` | `permission_required`, nhóm (Group) | CASL |
| Quyền theo dữ liệu | Policy + global scope | django-guardian, hoặc lọc queryset theo người dùng | CASL `accessibleBy` (Prisma / Mongoose) |
| Đăng xuất mọi phiên khác | `Auth::logoutOtherDevices()` | `update_session_auth_hash()` giữ phiên hiện tại, phiên khác mất hiệu lực khi đổi mật khẩu | Xoá phiên theo user trong kho phiên |

Tên API theo tài liệu chính thức, **chưa chạy thử** trên dự án thật.

## Bẫy

- Trả 401 cho "thiếu quyền" → client đi làm mới phiên, lặp vô tận.
- Chỉ ẩn nút ở giao diện, quên kiểm ở server → gọi thẳng API vẫn được.
- Kiểm quyền theo API nhưng quên quyền theo dữ liệu → đổi id xem được bản ghi phòng ban khác; tìm kiếm / xuất file lộ dữ liệu không được xem.
- Giao diện tự hẹn giờ làm mới token → nhiều tab tranh nhau, đăng xuất ngẫu nhiên.
- Đọc khoá bí mật bằng `env()` ngoài `config/` → hỏng sau `config:cache` ([[Coding - Quy ước viết code#Bẫy]]).

## Nguồn

- [OWASP — Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP — Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [OWASP — Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [spatie/laravel-permission](https://spatie.be/docs/laravel-permission)
