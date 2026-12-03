---
loai: ban-do
cap_nhat: 2026-12-03
---
# Review đúng chức năng

Nhóm Đúng chức năng: thay đổi làm đúng và đủ yêu cầu, đúng ở giá trị biên, khi chạy không theo thứ tự hoặc cùng lúc, khi làm hàng loạt hay nhập / xuất file. Phần lớn cần AI review có căn cứ hoặc người; có test thì thành Chắc chắn.

| File | Làm gì |
|---|---|
| [[Review đúng chức năng - Yêu cầu và luồng]] | Đủ tiêu chí chấp nhận, không làm thêm, nghiệp vụ không ghi rõ, khớp tài liệu; mọi nơi gọi, luồng phụ dùng chung code, vai trò, chuyển trạng thái, trả về sớm |
| [[Review đúng chức năng - Nhập liệu và trường hợp biên]] | Quy tắc từng trường, khoảng trắng, chuỗi dài, ký tự đặc biệt / toàn khổ, số, ngày, dán, email / URL, tìm kiếm; biên, rỗng / null, id không tồn tại, phân trang, so sánh, múi giờ, tiền |
| [[Review đúng chức năng - Bất đồng bộ và đồng thời]] | Promise, phản hồi cũ ghi đè mới, gỡ listener / timer; bấm nhiều lần, gửi lại form, thử lại; cập nhật cùng lúc, hai người sửa cùng bản ghi, xoá khi người khác đang dùng, trùng dữ liệu duy nhất |
| [[Review đúng chức năng - Hàng loạt, nhập và xuất file]] | Lỗi một phần, xoá bản ghi đang được tham chiếu, lô lớn; nhập file sai cột / mã hoá / trùng; xuất file rỗng / lớn, Excel BOM, CSV injection, PDF, tên file tải về |
