---
chu_de: review-dung-chuc-nang-hang-loat-nhap-xuat-file
cap_nhat: 2026-12-03
---
# Review đúng chức năng - Hàng loạt, nhập và xuất file

## Mô tả

**Tác dụng:** thao tác trên nhiều bản ghi cùng lúc (sửa, xoá hàng loạt) và nhập / xuất file (CSV, Excel, PDF) cho kết quả đúng, đủ, đúng mã hoá, không treo hệ thống khi dữ liệu lớn. File tải lên như một lớp bảo vệ: [[Review bảo mật - File và upload]].

**Dùng khi:** thêm / sửa thao tác hàng loạt, nhập file, xuất file, báo cáo.

## Quy ước

- Thao tác hàng loạt nói rõ khi một phần lỗi thì làm gì: huỷ tất cả (giao dịch), hoặc làm phần hợp lệ và báo danh sách lỗi.
- Nhập / xuất lớn chạy ở việc nền, có trạng thái và thông báo khi xong. Không chạy trong request của người dùng.

## Checklist

### Thao tác hàng loạt

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Một phần lỗi được xử lý đúng quy tắc (huỷ tất cả, hoặc báo từng dòng lỗi) | API, DB | Test; AI review | Chắc chắn khi có test | CI | Sửa / xoá hàng loạt |
| Xoá hàng loạt bản ghi đang được nơi khác tham chiếu bị chặn hoặc báo rõ | API, DB | Test; AI review | Chắc chắn khi có test | CI | Xoá hàng loạt |
| Lô rất lớn không vượt giới hạn request / thời gian; chia lô hoặc chạy việc nền | API, Service | AI review | Có căn cứ | Review AI | Thao tác hàng loạt |

Quyền trên từng bản ghi trong lô: [[Review bảo mật - Phân quyền]].

### Nhập file

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| File rỗng, chỉ có tiêu đề, sai cột, thiếu cột, thừa cột được báo rõ | API | Test với file mẫu | Chắc chắn khi có test | CI | Nhập file |
| Mã hoá khác UTF-8 (Shift_JIS, UTF-8 có BOM) được nhận đúng hoặc báo rõ | API | Test với file mẫu | Chắc chắn khi có test | CI | Nhập file |
| Mỗi dòng được validate như nhập tay; báo lỗi theo số dòng | API | Test; AI review | Chắc chắn khi có test | CI | Nhập file |
| Nhập lại cùng file không tạo dữ liệu trùng (hoặc có quy tắc cập nhật rõ) | API, DB | Test | Chắc chắn khi có test | CI | Nhập file |

### Xuất file

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Không có dữ liệu → file rỗng có tiêu đề hoặc thông báo, không lỗi | API, Web | Test | Chắc chắn khi có test | CI | Xuất file |
| Dữ liệu lớn: đủ số dòng, không hết bộ nhớ / quá thời gian (đọc theo lô, ghi dạng luồng) | API, Service | Test với dữ liệu lớn; AI review | Có căn cứ | Review AI | Xuất file |
| CSV mở bằng Excel không lỗi font (UTF-8 có BOM, hoặc mã hoá theo yêu cầu) | API | Kiểm thử thủ công | Cần người | Review PR | Xuất CSV |
| Ô bắt đầu bằng `=`, `+`, `-`, `@`, tab, CR được vô hiệu hoá (CSV injection) | API | Test; AI review | Chắc chắn khi có test | CI | Xuất CSV / Excel có dữ liệu người dùng nhập |
| PDF: trang, lề, đầu / chân trang, ngắt trang, font tiếng Nhật / tiếng Việt đúng | API, Web | Kiểm thử thủ công | Cần người | Review PR | Xuất PDF |
| Tên file tải về đúng, có ký tự không phải ASCII vẫn hiển thị đúng trên các trình duyệt / hệ điều hành | Web, API | Kiểm thử thủ công | Cần người | Review PR | Tải file |

Quyền xem dữ liệu khi xuất file: [[Review bảo mật - Phân quyền]].

## Nguồn

- [OWASP — CSV Injection](https://owasp.org/www-community/attacks/CSV_Injection)
- [MDN — Content-Disposition](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Disposition)
