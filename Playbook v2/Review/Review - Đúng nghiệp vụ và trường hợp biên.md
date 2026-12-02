---
chu_de: review-dung-nghiep-vu
cap_nhat: 2026-12-02
---
# Review - Đúng nghiệp vụ và trường hợp biên

## Mô tả

**Tác dụng:** khi đọc diff, kiểm thay đổi làm đúng và đủ điều được yêu cầu, không làm hỏng luồng khác, và không sai ở giá trị biên, dữ liệu rỗng, chạy đồng thời. Đây là những lỗi máy (lint, type, build) không thấy.

**Dùng khi:** mọi thay đổi hành vi, tức là không chỉ đổi tài liệu / định dạng ([[Review - Quy trình#Các mặt cần soi]]).

## Quy ước

- Đối chiếu với **tiêu chí chấp nhận** của việc (ticket, tài liệu tính năng), không với điều tự đoán. Thiếu tiêu chí → hỏi, không tự đặt ra.
- Mỗi thay đổi hành vi ghi: **trước làm gì → giờ làm gì → luồng nào có thể hỏng** (nơi gọi, nơi được gọi).
- Test, build, type check qua **chưa đủ**: đọc luồng chạy, đọc kiểu so với dữ liệu thật lúc chạy.
- Với mỗi thay đổi, nghĩ kịch bản thực tế: thành công, thất bại, đầu vào sai, phản hồi bất thường. Kịch bản nào chưa có test → ghi cho [[Review - Test]].

## Checklist

### Yêu cầu và luồng

- [ ] Làm đúng và đủ tiêu chí chấp nhận; không làm thêm thứ không được yêu cầu.
- [ ] Mọi nơi gọi hàm / API / component bị đổi vẫn đúng với hành vi mới (đã tìm trong cả repo).
- [ ] Luồng phụ dùng chung hàm với luồng chính không bị hỏng.
- [ ] Mỗi vai trò người dùng thấy đúng hành vi của vai trò đó.
- [ ] Trạng thái chuyển hợp lệ; thao tác trên bản ghi đã xoá / đã huỷ / đã hoàn tất bị chặn hoặc xử lý đúng.
- [ ] Trả về sớm (`return`, `throw`) không bỏ qua bước dọn dẹp, ghi log, giải phóng khoá.

### Giá trị biên và dữ liệu

- [ ] Điều kiện biên đúng: `<` / `<=`, phần tử đầu / cuối, lệch một (off-by-one), 0, số âm, giá trị tối đa.
- [ ] Rỗng / `null` / `undefined` / thiếu trường / danh sách rỗng được xử lý.
- [ ] Dữ liệu quá dài, trùng, sai định dạng, ký tự đặc biệt, Unicode, emoji.
- [ ] So sánh đúng ý: lỏng / chặt, chuỗi số với số, số thực (`0.1 + 0.2`), số lớn vượt giới hạn kiểu.
- [ ] Ngày giờ: lưu UTC, hiển thị theo múi giờ người dùng; ranh giới ngày / tháng / năm, năm nhuận, đổi giờ mùa hè.
- [ ] Tiền: không dùng số thực; làm tròn và đơn vị tiền theo quy ước dự án.

### Kiểu dữ liệu lúc chạy

- [ ] Kiểu khai báo khớp dữ liệu thật (trường có thể `null` thì kiểu có `null`).
- [ ] Dữ liệu từ ngoài (request, dịch vụ ngoài, JSON lưu trong DB, hàng đợi, `localStorage`) được kiểm cấu trúc và kiểu lúc chạy trước khi dùng. Không chỉ dựa vào HTTP status hay kiểm tay vài trường.
- [ ] Không ép kiểu (`as`, cast) để che chỗ dữ liệu có thể sai kiểu.

### Bất đồng bộ và đồng thời

- [ ] Có chờ kết quả (`await`), có xử lý lỗi; không có promise bị bỏ rơi.
- [ ] Hành động không chạy hai lần: bấm hai lần, gửi lại form, thử lại khi mạng chập chờn.
- [ ] BE · Hai request cùng lúc không làm sai dữ liệu: cập nhật nguyên tử ở DB, khoá, ràng buộc duy nhất (đọc rồi ghi là có thể sai).
- [ ] FE · Phản hồi của request cũ về sau request mới không ghi đè kết quả mới (huỷ request cũ hoặc bỏ kết quả cũ).
- [ ] Listener, timer, kết nối, subscription được gỡ / đóng khi không dùng.

## Bẫy

- Máy dev và máy chủ khác múi giờ → lệch ngày ở ranh giới.

## Nguồn

- [Google Engineering Practices — What to look for in a code review](https://google.github.io/eng-practices/review/reviewer/looking-for.html)
