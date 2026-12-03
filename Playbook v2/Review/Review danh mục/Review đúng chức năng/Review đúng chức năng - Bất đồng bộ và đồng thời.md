---
chu_de: review-dung-chuc-nang-bat-dong-bo-dong-thoi
cap_nhat: 2026-12-03
---
# Review đúng chức năng - Bất đồng bộ và đồng thời

## Mô tả

**Tác dụng:** kết quả vẫn đúng khi thao tác chạy không theo thứ tự hoặc chạy cùng lúc. Gồm các tình huống: bấm hai lần, gửi lại, hai request cùng lúc, hai người hoặc hai tab sửa cùng dữ liệu, phản hồi cũ về sau phản hồi mới. Test thường chạy tuần tự nên khó thấy những lỗi này. Đây là việc [[Review nền tảng - Phân loại kiểm tra#Luôn cần người]].

**Dùng khi:** thao tác ghi dữ liệu, gọi bất đồng bộ, việc nền, thao tác người dùng có thể lặp, dữ liệu nhiều người cùng sửa.

## Quy ước

- Mọi thao tác ghi phải an toàn khi bị gọi hai lần (idempotent), hoặc bị chặn lần thứ hai.
- Ràng buộc "không trùng", "không âm", "không vượt" đặt ở DB (ràng buộc, cập nhật nguyên tử, khoá); không đọc lên kiểm rồi mới ghi.
- Hai người sửa cùng bản ghi: chọn rõ một cách. Một là khoá lạc quan (cột phiên bản / `updated_at`, lệch thì báo xung đột). Hai là chấp nhận ghi sau thắng, ghi rõ trong tài liệu.

## Checklist

### Bất đồng bộ

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Promise được `await` hoặc xử lý lỗi; không có promise bị bỏ rơi | Web, Extension, API, Service (JS / TS) | Tự động: `@typescript-eslint/no-floating-promises` | Chắc chắn khi đã bật luật | CI | Gọi bất đồng bộ |
| Phản hồi của request cũ về sau request mới không ghi đè kết quả mới (huỷ request cũ hoặc bỏ kết quả cũ) | Web, Extension | AI review; kiểm thử thủ công với mạng chậm | Cần người | Review PR | Tìm kiếm khi gõ, bộ lọc, chuyển tab nhanh |
| Listener, timer, kết nối, subscription được gỡ / đóng khi không dùng | Web, Extension, Service | AI review | Có căn cứ | Review AI | Thêm listener / timer / kết nối |

### Thao tác lặp

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Bấm nhiều lần (nút gửi, sắp xếp, tìm kiếm, phân trang), kể cả khi đang tải: không gửi trùng, không lỗi | Web, Extension | Test đầu-cuối; kiểm thử thủ công | Chắc chắn khi có test; không thì Cần người | CI / Review PR | Nút gửi, thao tác ghi |
| Gửi lại form (reload sau khi gửi, back rồi gửi lại) không tạo bản ghi trùng | Web, API | Test; AI review (khoá idempotency, chuyển hướng sau POST) | Có căn cứ | Review AI | Form tạo / thanh toán |
| Thử lại khi mạng chập chờn / việc nền chạy lại không làm hai lần một việc | API, Service | AI review: khoá idempotency, kiểm đã xử lý | Có căn cứ | Review AI | API ghi, việc nền, webhook nhận vào |

### Đồng thời

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Hai request cùng lúc không làm sai dữ liệu: cập nhật nguyên tử ở DB, khoá, ràng buộc duy nhất | API, Service, DB | AI review; test đồng thời nếu có | Cần người | Review PR | Trừ / cộng số lượng, số dư, tạo mã duy nhất |
| Hai người / hai tab sửa cùng bản ghi: không ghi đè im lặng (khoá lạc quan hoặc quy tắc đã ghi) | Web, API | AI review + kiểm thử thủ công hai tab | Cần người | Review PR | Màn hình sửa bản ghi |
| Một người xoá trong lúc người khác đang sửa / đang dùng bản ghi đó ở màn khác: báo rõ, không lỗi 500, không tạo dữ liệu mồ côi | Web, API, DB | AI review + kiểm thử thủ công | Cần người | Review PR | Xoá, bản ghi được tham chiếu |
| Hai người cùng thêm dữ liệu phải duy nhất: chỉ một bản ghi được tạo, người kia nhận lỗi rõ | API, DB | Ràng buộc duy nhất ở DB + test | Chắc chắn khi có ràng buộc và test | CI | Dữ liệu không được trùng |

Quyền bị thu hồi khi người dùng đang thao tác: [[Review bảo mật - Phân quyền]]; tài khoản bị khoá: [[Review bảo mật - Xác thực và phiên]].

## Bẫy

- Kiểm "đã tồn tại chưa" rồi mới insert → hai request cùng lúc đều thấy "chưa", tạo hai bản ghi.
- Khoá nút ở giao diện mà server không chống lặp → gọi thẳng API hoặc mạng gửi lại vẫn trùng.

## Nguồn

- [typescript-eslint — no-floating-promises](https://typescript-eslint.io/rules/no-floating-promises/)
- [Stripe — Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
- [Martin Fowler — Optimistic Offline Lock](https://martinfowler.com/eaaCatalog/optimisticOfflineLock.html)
