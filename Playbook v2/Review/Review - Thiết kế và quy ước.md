---
chu_de: review-thiet-ke
cap_nhat: 2026-12-02
---
# Review - Thiết kế và quy ước

## Mô tả

**Tác dụng:** khi đọc diff, kiểm code đặt đúng chỗ, dùng lại cái đã có, dễ đọc, theo quy ước của dự án. Đây là phần lint không phán được.

**Dùng khi:** thêm / sửa code, script, cấu hình ([[Review - Quy trình#Các mặt cần soi]]). Quy ước viết code chi tiết (cấu trúc thư mục, đặt tên, thứ tự import…) thuộc phần Coding của Playbook v2 (viết sau) và quy ước của dự án.

## Quy ước

- Chỉ báo khi **vi phạm quy ước có ghi** của dự án hoặc **có rủi ro thật**; không báo theo sở thích.
- Code mới phải giống code xung quanh (cách đặt tên, cấu trúc, cách xử lý).

## Checklist

- [ ] Code nằm đúng lớp: validate ở biên, nghiệp vụ ở lớp nghiệp vụ, truy vấn ở lớp dữ liệu, lớp nhận request mỏng.
- [ ] Dùng lại phần chung đã có (validate, xử lý lỗi, thông báo, hằng số, helper), không viết lại.
- [ ] Gộp code trùng chỉ khi **cùng ý nghĩa**; không tạo lớp chung khi mới có một chỗ dùng.
- [ ] Không có cách đơn giản hơn mà vẫn đủ yêu cầu.
- [ ] Tên nói đúng làm gì / là gì; một khái niệm dùng một tên trong cả dự án.
- [ ] Không có số / chuỗi "ma thuật": dùng hằng số, enum, key thông báo.
- [ ] Hàm / class / file làm một việc; quá dài thì tách.
- [ ] Phạm vi truy cập hẹp nhất đủ dùng (private / protected / không export).
- [ ] Kiểu cụ thể; `any`, ép kiểu, tắt kiểm kiểu chỉ khi có lý do ghi ngay bên cạnh.
- [ ] Comment nói **vì sao**; không lặp lại điều code đã rõ, không mô tả hành vi cũ.
- [ ] Refactor không lẫn đổi hành vi trong cùng commit.

