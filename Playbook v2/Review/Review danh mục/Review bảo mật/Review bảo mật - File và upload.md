---
chu_de: review-bao-mat-file-upload
cap_nhat: 2026-12-03
---
# Review bảo mật - File và upload

## Mô tả

**Tác dụng:** file người dùng tải lên không chạy được như code, không ghi đè / đọc trộm file khác, không làm đầy ổ đĩa, không mang mã độc tới người khác; file tải về chỉ tới đúng người được xem. Tương ứng chương xử lý file (File Handling) của OWASP ASVS.

**Dùng khi:** thay đổi chạm tới upload, lưu file, giải nén, tải về, đường dẫn file tạo từ dữ liệu người dùng. Nhập / xuất CSV, Excel, PDF về nghiệp vụ: [[Review đúng chức năng - Hàng loạt, nhập và xuất file]].

## Quy ước

- File mới tải lên ở trạng thái **chờ**: quét virus (dịch vụ quét / cloud) xong mới cho dùng; không đạt thì khoá.
- Lưu file ngoài thư mục web và ngoài nơi chạy code; tên lưu do server sinh.

## Checklist

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Kiểm loại file theo **nội dung** (magic bytes), không chỉ theo đuôi / MIME client gửi; danh sách loại cho phép | API | Test với file đổi đuôi (`.exe` → `.jpg`); AI review | Chắc chắn khi có test | CI | Upload |
| Giới hạn dung lượng mỗi file, số file mỗi lần, tổng dung lượng | API | Test; AI review cấu hình server / proxy | Chắc chắn khi có test | CI | Upload |
| Đổi tên khi lưu; không dùng tên / đường dẫn người dùng gửi để ghi file | API | AI review | Có căn cứ | Review AI | Lưu file |
| Đường dẫn file tạo từ đầu vào bị giới hạn trong thư mục cho phép (chặn `../`) | API, Service | Công cụ hỗ trợ: CodeQL; AI review | Cần xem cảnh báo | CI; Review AI | Đọc / ghi file theo tham số |
| Giải nén chặn đường dẫn thoát thư mục (zip slip) và file nén quá lớn khi bung ra (zip bomb) | API, Service | AI review | Có căn cứ | Review AI | Giải nén |
| File chờ quét virus; không đạt thì khoá, không cho tải | API, Service, Bên thứ ba | AI review luồng trạng thái | Có căn cứ | Review AI | Upload |
| Link tải tạm (presigned URL) có hạn ngắn, không đoán được; quyền tải về theo [[Review bảo mật - Phân quyền]] | API | Test; AI review | Chắc chắn khi có test | CI | Tải file |
| File người dùng trả về với `Content-Disposition: attachment` hoặc từ domain riêng, không chạy được như trang của mình | API, Hạ tầng | AI review; kiểm header | Có căn cứ | Review AI | Phục vụ file người dùng |
| Tên file dài, ký tự đặc biệt, Unicode, trùng tên, tải lên nhiều lần cùng tên được xử lý đúng | API | Test | Chắc chắn khi có test | CI | Upload |
| Ảnh công khai được xoá metadata (EXIF: vị trí GPS, thiết bị) khi dự án yêu cầu | Web, API | AI review; test với ảnh có EXIF | Có căn cứ | Review AI | Upload ảnh |

## Bẫy

- Kiểm loại file ở client → gửi thẳng API là qua.
- Ảnh SVG được coi là ảnh an toàn → SVG chứa script, mở trực tiếp là chạy.

## Nguồn

- [OWASP — File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) (V5 File Handling)
