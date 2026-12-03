---
chu_de: review-du-lieu-toan-ven-xoa-sao-luu
cap_nhat: 2026-12-03
---
# Review dữ liệu - Toàn vẹn, xoá và sao lưu

## Mô tả

**Tác dụng:** dữ liệu ghi vào luôn nhất quán (không nửa vời, không mồ côi, không vi phạm luật), xoá đúng quy ước và dọn đủ thứ đi kèm, dữ liệu mới nằm trong phạm vi sao lưu và phục hồi được.

**Dùng khi:** thay đổi chạm tới ghi nhiều bảng, giao dịch, gửi mail / hàng đợi sau khi ghi, xoá dữ liệu, bảng / kho lưu mới (bảng, bucket, kho file). Hai người ghi cùng lúc: [[Review đúng chức năng - Bất đồng bộ và đồng thời#Đồng thời]]. Thời hạn lưu dữ liệu cá nhân: [[Review bảo mật - Bí mật, cấu hình và thư viện#Bí mật và dữ liệu nhạy cảm]].

## Quy ước

- Luật dữ liệu (khoá ngoại, duy nhất, không rỗng, kiểm giá trị) đặt ở DB. Code kiểm trước để báo lỗi dễ hiểu, nhưng DB là chốt cuối.
- Việc ra ngoài (gửi mail, đẩy hàng đợi, gọi API, xoá file) chạy **sau khi giao dịch đã lưu xong**, không chạy bên trong giao dịch.

## Checklist

### Ràng buộc và giao dịch

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Ràng buộc (khoá ngoại, duy nhất, không rỗng, `CHECK`) đặt ở DB, không chỉ ở code | DB | AI review migration so với luật nghiệp vụ | Có căn cứ | Review AI | Bảng, cột mới |
| Ghi nhiều bước (nhiều bảng, nhiều bản ghi) nằm trong một giao dịch; lỗi giữa chừng thì không còn dữ liệu dở | API, DB | AI review; test gây lỗi giữa chừng | Chắc chắn khi có test; không thì Có căn cứ | Review AI | Ghi nhiều bước |
| Gửi mail / đẩy hàng đợi / gọi API chạy sau khi giao dịch lưu xong (`afterCommit` của Laravel, `transaction.on_commit` của Django, hoặc bảng outbox) | API, Service | AI review | Có căn cứ | Review AI | Việc ra ngoài sau khi ghi |
| Giao dịch không bao gọi mạng / xử lý lâu (giữ khoá DB lâu) | API, DB | AI review | Có căn cứ | Review AI | Giao dịch mới |
| Ghi dữ liệu dẫn xuất (tổng, đếm, trạng thái cha) cập nhật cùng lúc với dữ liệu gốc, hoặc có việc tính lại | API, DB | AI review | Có căn cứ | Review AI | Cột tổng / đếm, trạng thái tính từ bảng con |

### Xoá dữ liệu

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Xoá theo quy ước dự án (xoá mềm / thùng rác / xoá cứng) | API, DB | AI review | Có căn cứ | Review AI | Chức năng xoá |
| Xoá cha thì con xử lý đúng ý: xoá theo, đặt null, hoặc chặn (khai báo ở khoá ngoại) | DB | AI review; test | Chắc chắn khi có test | CI | Xoá bản ghi có quan hệ |
| Xoá dọn cả thứ đi kèm: file / object lưu trữ, cache, chỉ mục tìm kiếm, bản ghi phụ | API, Service | AI review | Có căn cứ | Review AI | Chức năng xoá |
| Xoá mềm: mọi truy vấn lọc bản ghi đã xoá (scope chung của model), kể cả truy vấn viết tay, báo cáo, xuất file | API, DB | AI review: tìm truy vấn viết tay | Có căn cứ | Review AI | Bảng xoá mềm, truy vấn mới |
| Xoá mềm + ràng buộc duy nhất: bản ghi đã xoá không chặn tạo lại cùng giá trị (index duy nhất có điều kiện) | DB | AI review; test | Chắc chắn khi có test | CI | Bảng xoá mềm có cột duy nhất |
| Khôi phục bản ghi xoá mềm khôi phục đúng cả bản ghi con / quan hệ | API, DB | Test; kiểm thử thủ công | Chắc chắn khi có test; không thì Cần người | CI / Review PR | Chức năng khôi phục |

### Sao lưu và phục hồi

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Bảng / DB / bucket / kho file mới nằm trong phạm vi sao lưu | DB, Hạ tầng | Review thủ công cấu hình sao lưu | Cần người | Review PR | Kho lưu mới |
| Trước thao tác rủi ro (migration không đảo ngược, xoá hàng loạt bằng script) có bản sao lưu và biết cách khôi phục | DB | Review thủ công | Cần người | Review PR | Migration rủi ro, script sửa dữ liệu |
| Khôi phục từ bản sao lưu đã được thử, đạt thời gian và lượng dữ liệu mất chấp nhận được (RTO, RPO) | DB, Hạ tầng | Kiểm thử thủ công: diễn tập khôi phục | Cần người | Định kỳ | Đổi cách sao lưu, định kỳ |

## Bẫy

- Xoá bằng truy vấn trực tiếp (bỏ qua model / sự kiện của framework) → file / object đi kèm không được dọn, scope xoá mềm không chạy.
- Gửi mail trong giao dịch, sau đó giao dịch bị huỷ → người dùng nhận mail về việc không xảy ra.
- Có sao lưu nhưng chưa từng thử khôi phục → lúc cần mới biết bản sao lưu hỏng hoặc thiếu.

## Nguồn

- [Microservices.io — Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html)
- [Laravel — Database Transactions (afterCommit)](https://laravel.com/docs/queues#jobs-and-database-transactions)
- [Django — transaction.on_commit](https://docs.djangoproject.com/en/stable/topics/db/transactions/#performing-actions-after-commit)
- [PostgreSQL — Partial Indexes](https://www.postgresql.org/docs/current/indexes-partial.html)
