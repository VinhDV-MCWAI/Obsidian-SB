---
chu_de: review-hop-dong
cap_nhat: 2026-12-02
---
# Review - Hợp đồng và tương thích

## Mô tả

**Tác dụng:** khi đọc diff, kiểm mọi thứ nơi khác đang dựa vào (API, sự kiện, cấu hình, tên trường, key đa ngôn ngữ, phiên bản thư viện) vẫn khớp ở cả hai đầu, và bên đang dùng bản cũ không bị hỏng.

**Dùng khi:** thay đổi chạm tới API (route, tham số, dạng phản hồi), sự kiện / hàng đợi / webhook, cấu hình, biến môi trường, key đa ngôn ngữ, tên trường form / DB, phiên bản thư viện ([[Review - Quy trình#Các mặt cần soi]]).

## Quy ước

- Đổi thứ mà nơi khác đang dùng → sửa mọi chỗ dùng trong cùng thay đổi, ghi vào mô tả PR ([[Git - Pull request#Mẫu mô tả PR]]).
- File sinh ra từ đặc tả (kiểu dữ liệu, client API) phải được **sinh lại**, không sửa tay.
- Phá tương thích chỉ khi đã có quyết định; đánh dấu rõ trong commit ([[Git - Commit]]).
- Nâng thư viện bản lớn (major) để thành PR riêng.

## Checklist

### Khớp hai đầu

- [ ] Tên trường khớp suốt chuỗi: form ↔ request ↔ validate ↔ DB / API ↔ phản hồi ↔ hiển thị.
- [ ] Route ↔ link / điều hướng; selector ↔ markup.
- [ ] Key đa ngôn ngữ mới có trong từ điển của **mọi** ngôn ngữ.
- [ ] Cấu hình / biến môi trường mới có đủ ở: nơi đọc, `.env.example`, cấu hình CI / triển khai, tài liệu chạy local.
- [ ] Sự kiện / hàng đợi / webhook: bên gửi và bên nhận cùng dạng dữ liệu.

### Tương thích với bên đang dùng bản cũ

- [ ] Đặc tả API và kiểu dữ liệu phía client đã sinh lại, không còn khác biệt.
- [ ] Client cũ vẫn chạy (app đã phát hành, dịch vụ khác, tab trình duyệt đang mở bản cũ): không xoá / đổi nghĩa / đổi kiểu trường đang dùng; trường mới là tuỳ chọn.
- [ ] BE · Tin nhắn cũ còn nằm trong hàng đợi vẫn xử lý được sau khi đổi dạng.
- [ ] Thay đổi phá tương thích có đánh dấu, có hướng dẫn nâng cấp, có kế hoạch cho bên đang dùng.

### Thư viện

- [ ] Chỉ đổi thư viện cần cho việc này; không nâng thư viện ngoài phạm vi việc.
- [ ] Đã đọc changelog: thay đổi phá tương thích, hành vi mặc định đổi, bản Node / PHP / Python tối thiểu.
- [ ] Đã xét ảnh hưởng tới giao diện (component, style đổi mặc định), logic, và tương thích với thư viện khác (peer dependency).
- [ ] Lockfile đổi khớp với khai báo thư viện, sinh bằng đúng trình quản lý gói của dự án.

## Bẫy

- Đổi tên trường ở server, client vẫn đọc tên cũ → hiển thị rỗng, không lỗi nào báo, máy không bắt được.
- Nâng bản vá (patch) tưởng an toàn nhưng thư viện đổi hành vi mặc định → giao diện / logic đổi âm thầm.

## Nguồn

- [Semantic Versioning](https://semver.org/)
