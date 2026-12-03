---
chu_de: review-dung-chuc-nang-yeu-cau-luong
cap_nhat: 2026-12-03
---
# Review đúng chức năng - Yêu cầu và luồng

## Mô tả

**Tác dụng:** thay đổi làm đúng và đủ điều được yêu cầu, không làm thêm, không làm hỏng luồng khác đang dùng chung code. Máy (lint, type, build, test chạy qua) không chứng minh được những điều này.

**Dùng khi:** mọi thay đổi hành vi, tức là không chỉ đổi tài liệu / định dạng.

## Quy ước

- Đối chiếu với **tiêu chí chấp nhận** của việc (ticket, tài liệu tính năng), không với điều tự đoán. Thiếu tiêu chí → hỏi, không tự đặt ra.
- Mỗi thay đổi hành vi ghi ba ý: **trước làm gì → giờ làm gì → luồng nào có thể hỏng** (nơi gọi, nơi được gọi).
- Nghĩ kịch bản thực tế: thành công, thất bại, đầu vào sai, phản hồi bất thường. Kịch bản nào chưa có test → ghi lại để soi ở nhóm Test.

## Checklist

### So với yêu cầu và tài liệu

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Làm đúng và đủ mọi tiêu chí chấp nhận | Mọi | AI review: đối chiếu từng tiêu chí với code + test | Có căn cứ | Review AI | Mọi thay đổi hành vi |
| Không làm thêm thứ không được yêu cầu | Mọi | AI review | Có căn cứ | Review AI | Mọi thay đổi hành vi |
| Nghiệp vụ tài liệu không ghi rõ được hiểu đúng ý người yêu cầu | Mọi | Review thủ công, hỏi người yêu cầu | Cần người | Review PR | Quy tắc nghiệp vụ mới |
| Hành vi khớp tài liệu đang có (tài liệu tính năng, đặc tả API, README); lệch thì sửa một bên | Mọi | AI review | Có căn cứ | Review AI | Hành vi có trong tài liệu |

### Luồng và nơi gọi

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Mọi nơi gọi hàm / API / component bị đổi vẫn đúng với hành vi mới | Mọi | AI review: tìm nơi gọi trong cả repo | Có căn cứ | Review AI | Đổi chữ ký, đổi hành vi hàm dùng chung |
| Luồng phụ dùng chung code với luồng chính không bị hỏng | Mọi | AI review + test hồi quy | Có căn cứ | Review AI | Sửa code dùng chung |
| Mỗi vai trò người dùng thấy đúng hành vi của vai trò đó | Web, API | AI review + kiểm thử thủ công theo từng vai trò | Cần người | Review PR | Hành vi khác nhau theo vai trò |
| Trạng thái chuyển hợp lệ; thao tác trên bản ghi đã xoá / đã huỷ / đã hoàn tất bị chặn hoặc xử lý đúng | API, Service | AI review: liệt kê trạng thái và chuyển trạng thái | Có căn cứ | Review AI | Có trạng thái, quy trình nhiều bước |
| Trả về sớm (`return`, `throw`) không bỏ qua bước dọn dẹp, ghi log, giải phóng khoá | Mọi | AI review | Có căn cứ | Review AI | Thêm nhánh trả về sớm |

## Nguồn

- [Google Engineering Practices — What to look for in a code review](https://google.github.io/eng-practices/review/reviewer/looking-for.html)
- [ISTQB — Certified Tester Foundation Level v4.0](https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0) (kiểm thử chuyển trạng thái)
