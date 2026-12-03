---
loai: ban-do
cap_nhat: 2026-12-03
---
# Review dữ liệu

Nhóm Dữ liệu: đổi cấu trúc DB an toàn với dữ liệu thật và bản code đang chạy; dữ liệu ghi / xoá nhất quán; sao lưu và phục hồi được. CI kiểm phần chạy được trên DB trống; phần chạm dữ liệu thật cần người.

| File | Làm gì |
|---|---|
| [[Review dữ liệu - Migration và seeder]] | Migrate / quay lui chạy được, thiếu migration, sửa migration cũ; cột bắt buộc, ràng buộc mới, đổi theo hai bước, bảng lớn, không đảo ngược được; kiểu cột, bộ mã; seed chạy lại an toàn, không dữ liệu thật |
| [[Review dữ liệu - Toàn vẹn, xoá và sao lưu]] | Ràng buộc ở DB, giao dịch, việc ra ngoài sau khi lưu, dữ liệu dẫn xuất; xoá cha / con, dọn thứ đi kèm, xoá mềm; phạm vi sao lưu, sao lưu trước thao tác rủi ro, thử khôi phục |
