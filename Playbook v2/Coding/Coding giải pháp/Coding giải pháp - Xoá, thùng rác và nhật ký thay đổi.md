---
chu_de: coding-giai-phap-xoa-nhat-ky
cap_nhat: 2026-12-04
---
# Coding giải pháp - Xoá, thùng rác và nhật ký thay đổi

## Mô tả

**Tác dụng:** xoá nhầm khôi phục được; dữ liệu đã xoá không lộ ở đâu; ai thêm, sửa, xoá gì, lúc nào đều tra được. Nhật ký thay đổi là **dữ liệu nghiệp vụ** người dùng xem được, khác log kỹ thuật ([[Coding - Lỗi, log và phản hồi API#Log]]).

**Dùng khi:** dữ liệu người dùng tạo có xoá; cần lịch sử thao tác. Ràng buộc, index cho xoá mềm ở [[Coding - DB#Xoá mềm]]; hộp xác nhận ở [[Coding - Giao diện#Dialog và xác nhận]]. Review soi ở [[Review dữ liệu - Toàn vẹn, xoá và sao lưu#Xoá dữ liệu]].

## Quy ước

### Mức xoá

| Mức | Khi | Khôi phục | Hỏi lại |
|---|---|---|---|
| Xoá mềm (vào thùng rác) | Mặc định cho dữ liệu người dùng tạo | Được, trong thời hạn giữ | Không; toast có nút "Hoàn tác" |
| Xoá vĩnh viễn | Người dùng chọn trong thùng rác, hoặc hết hạn giữ | Không | Luôn hỏi |

### Thùng rác

- Hiện: tên, vị trí cũ, ngày xoá, ai xoá, **còn mấy ngày**; lọc theo tên.
- Khôi phục về đúng chỗ cũ; chỗ cũ đã bị xoá → khôi phục / tạo lại cả các cấp cha. Tên đã bị thứ khác dùng → `tên (restored)`, `tên (restored 2)`.
- Khôi phục mục mà dữ liệu thật đã mất → 422 với câu rõ; quá hạn → 404.
- Xoá cha: hành vi với con rõ ràng (xoá kèm, chặn, chuyển).
- Bản ghi đã xoá không hiện ở danh sách, tìm kiếm, trang công khai, thống kê, xuất file.
- Việc định kỳ xoá hẳn mục quá hạn, xoá cả phần đi kèm (ảnh nhỏ, file trong kho, chỉ mục tìm kiếm).
- Có cột `deleted_at` và `deleted_by` riêng; không lấy ngày xoá từ `updated_at`.

### Thùng rác bằng phiên bản của kho file

Kho bật lưu phiên bản: xoá chỉ đặt dấu đã xoá, khôi phục là gỡ dấu, xoá vĩnh viễn là xoá mọi phiên bản.

- Luật vòng đời xoá phiên bản cũ sau thời hạn giữ; thiếu luật này thì file đã xoá **không bao giờ** giải phóng dung lượng.
- Ảnh nhỏ đi kèm không đặt dấu xoá, để thùng rác vẫn hiển thị được.
- **Sao lưu phải gồm cả phiên bản cũ**: công cụ đồng bộ thường chỉ chép bản mới nhất → sau khi khôi phục từ sao lưu, thùng rác hiện tên file nhưng bấm khôi phục thì lỗi.

### Nhật ký thay đổi

- **Một bảng chung**: loại bản ghi, mã bản ghi, việc, giá trị cũ, giá trị mới, người làm, IP, thời điểm, nguồn.
- Ghi tự động ở tầng dữ liệu (sự kiện thêm / sửa / xoá của model), không gọi tay từng chỗ. Thay đổi bằng truy vấn hàng loạt không qua model thì ghi tay.
- **Chỉ đọc**: không API nào sửa / xoá dòng nhật ký.

| Việc | Ghi |
|---|---|
| Thêm | Giá trị mới |
| Sửa | Chỉ các ô thay đổi: cũ → mới |
| Xoá, xoá vĩnh viễn | Ảnh chụp bản ghi trước khi xoá |
| Khôi phục | Vị trí sau khôi phục |
| Đổi vai trò / quyền | Danh sách quyền trước / sau |
| Đăng nhập, đăng xuất | Người, IP |
| Đăng nhập sai | **Chỉ tên đã gõ**, không mã tài khoản |
| Thay đổi do công cụ / tự động | Nguồn (`via: importer`) |

Không bao giờ ghi mật khẩu, token, mã ghi nhớ đăng nhập.

Hiển thị: màn hình nhật ký (mới nhất trước, lọc theo loại / người / khoảng ngày, xem từng ô cũ → mới); lịch sử của đúng bản ghi dưới form sửa.

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Thời hạn giữ thùng rác | 30 ngày | Luật / hợp đồng quy định khác | Hằng số, luật vòng đời kho |
| Thời hạn giữ nhật ký | 1 năm trong DB, cũ hơn chuyển kho lưu trữ | Luật kế toán / kiểm toán yêu cầu dài hơn | Việc định kỳ |
| Ghi nhật ký | Thư viện của framework ([[Coding - Chia lớp và phần dùng chung#Dùng thư viện có sẵn]]) | Cần lịch sử đầy đủ để khôi phục phiên bản → bảng lịch sử theo từng bảng (django-simple-history) | Model |
| Thùng rác cho file | Phiên bản của kho | Kho không có phiên bản → chuyển file sang tiền tố `trash/` | Lớp bọc kho file |

## Bẫy

- Truy vấn quên lọc bản ghi đã xoá ở một chỗ (tìm kiếm, xuất file, truy vấn viết tay) → dữ liệu "đã xoá" vẫn lộ.
- Ghi nhật ký trong cùng giao dịch với thao tác lỗi → rollback mất nhật ký, nhất là đăng nhập sai ([[Coding - Lỗi, log và phản hồi API#Giao dịch]]).
- Cập nhật hàng loạt bằng một câu `UPDATE` không qua model → không có dòng nhật ký nào.
- Bảng nhật ký lớn nhanh mà thiếu index (loại, mã bản ghi, thời điểm) → màn hình lịch sử chậm.
- Bỏ một tính năng: dòng nhật ký cũ vẫn còn → giao diện phải hiển thị được loại dữ liệu không còn tồn tại.

## Nguồn

- [AWS S3 — Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)
- [spatie/laravel-activitylog](https://spatie.be/docs/laravel-activitylog)
- [django-simple-history](https://django-simple-history.readthedocs.io/)
