---
chu_de: coding-chia-lop
cap_nhat: 2026-12-04
---
# Coding - Chia lớp và phần dùng chung

## Mô tả

**Tác dụng:** biết code đặt ở lớp nào, phụ thuộc theo chiều nào, khi nào tách ra dùng chung; những thứ lặp ở mọi API / màn hình được dựng **một lần** nên AI và người viết không mỗi chỗ một kiểu.

**Dùng khi:** bắt đầu dự án; thêm tính năng mới; định tách / gộp code dùng chung; chọn thư viện cho việc hay gặp. Dự án / framework đã có kiến trúc thì theo dự án. Review soi ở [[Review mã nguồn - Thiết kế, đặt tên và comment#Thiết kế]].

## Quy ước

### Lớp phía server

```
Route → Lớp cắt ngang → Validate → Xử lý request → Nghiệp vụ → Truy cập dữ liệu → DB
                                         └──► Định dạng đầu ra ──► Bọc phản hồi
```

| Lớp | Làm | Không làm |
|---|---|---|
| Route | Đường dẫn, phương thức, gắn lớp cắt ngang | Logic |
| Lớp cắt ngang (middleware) | Xác thực, quyền, giao dịch, bọc phản hồi, giới hạn tần suất, mã request | Nghiệp vụ riêng của một tính năng |
| Validate | Kiểm và chuẩn hoá đầu vào ([[Coding - Validate]]) | Ghi DB, gọi dịch vụ ngoài (trừ kiểm tồn tại) |
| Xử lý request (controller) | Nhận dữ liệu đã kiểm, gọi **một** hàm nghiệp vụ, trả kết quả | Truy vấn DB, nghiệp vụ, nuốt lỗi |
| Nghiệp vụ (service / action) | Quy tắc nghiệp vụ, điều phối nhiều nguồn, ném lỗi nghiệp vụ | Biết về HTTP (request, mã HTTP, cookie) |
| Truy cập dữ liệu (model / repository) | Truy vấn, quan hệ, phạm vi truy vấn đơn giản | Quy tắc nghiệp vụ |
| Định dạng đầu ra (resource / serializer) | Chọn trường trả về, ẩn trường nhạy cảm | Truy vấn thêm (gây N+1) |

Việc nền, bộ nghe sự kiện gọi cùng lớp nghiệp vụ, không chép logic.

### Lớp phía giao diện

| Lớp | Vai trò |
|---|---|
| Trang / route | Ghép thành phần, đọc tham số URL |
| Thành phần tính năng | Giao diện + trạng thái của một tính năng |
| Thành phần dùng chung | Nút, dialog, bảng, ô nhập; không biết nghiệp vụ ([[Coding - Giao diện]]) |
| Lớp gọi API | Một client chung cho mọi lời gọi; dữ liệu server qua **một** lớp cache, khoá truy vấn đặt ở một nơi |
| Kiểu dữ liệu, schema form | Sinh từ đặc tả API ([[Coding - Dùng chung giữa FE và BE#Sinh từ đặc tả API]]) |

### Phạm vi dùng chung

| Dùng ở | Đặt ở | Được import |
|---|---|---|
| Một hàm / module | Tại chỗ | — |
| Một cụm tính năng | Thư mục của cụm (`features/media/`, `app/Domain/Media/`) | Phần dùng chung toàn hệ thống, chính cụm |
| Toàn hệ thống, **cùng khái niệm** | Thư mục dùng chung (`shared/`, `app/Support/`) | Không import code của tính năng |
| Code sinh tự động | Thư mục riêng (`generated/`) | Không sửa tay |

- Chỉ tách ra dùng chung khi có **≥ 2 chỗ dùng thật**. Interface chỉ khi có ≥ 2 cài đặt thật, hoặc cần thay khi test (dịch vụ ngoài).
- Giống công thức nhưng **khác nghĩa** → không gộp.

### Thành phần định nghĩa một lần

Dựng trước khi viết tính năng đầu tiên; mỗi thứ một nơi, mọi chỗ khác gọi vào. Ghi đường dẫn từng thứ vào `AGENTS.md`, mục dùng chung ([[Công cụ AI - Thiết lập dự án cho AI#AGENTS.md]]).

| Thành phần | Chi tiết |
|---|---|
| Xử lý lỗi tập trung, khung phản hồi, giao dịch, mã request, log có cấu trúc | [[Coding - Lỗi, log và phản hồi API]] |
| Lớp cấu hình | [[#Cấu hình]] |
| Hằng số, enum, khoá thông báo, định dạng ngày giờ / tiền | [[Coding - Dùng chung giữa FE và BE]] |
| Luật validate theo loại trường; request danh sách (phân trang, sắp xếp, lọc) | [[Coding - Validate]] |
| Xác thực, phân quyền (server chặn, giao diện chỉ ẩn nút) | [[Coding giải pháp - Đăng nhập, phiên và phân quyền]] |
| Lớp bọc kho file | [[Coding giải pháp - Upload và kho file]] |
| Lịch sử thao tác (audit) | [[Coding giải pháp - Xoá, thùng rác và nhật ký thay đổi]] |
| Lớp bọc mỗi dịch vụ ngoài (mail, API bên thứ ba); khoá chống ghi đè; chống gửi trùng | [[Coding giải pháp - Cache, hiệu năng và dịch vụ ngoài]] |
| Việc nền + theo dõi tiến độ | [[Coding giải pháp - Việc nền và dữ liệu dở dang]] |
| Slug | [[Coding giải pháp - URL và SEO]] |
| Health check | [[Review danh mục - Tin cậy và vận hành#Log và theo dõi]] |
| API client chung, gắn lỗi server vào ô nhập, thông báo toàn cục | [[Coding - Giao diện]] |

### Cấu hình

- Code chỉ đọc cấu hình qua **một lớp cấu hình**, không đọc thẳng biến môi trường ở chỗ khác.
- Khi khởi động, kiểm mọi biến bắt buộc bằng schema; thiếu / sai kiểu → dừng với thông báo nêu tên biến ([[Deploy - Cấu hình và bí mật]] nêu yêu cầu):
  - TS: schema zod cho `process.env`, parse một lần lúc khởi động, export đối tượng đã parse.
  - Python: `BaseSettings` của pydantic-settings.
  - Laravel: chỉ gọi `env()` trong `config/*.php` (sau `php artisan config:cache`, `env()` ở chỗ khác trả `null`), nơi khác đọc qua `config()`; kiểm khoá bắt buộc trong `AppServiceProvider::boot()`.
- Giá trị mặc định là giá trị an toàn (debug tắt, cookie `Secure`); môi trường dev mới nới.

### Dùng thư viện có sẵn

Việc hay gặp và dễ sai về bảo mật: dùng thư viện được duy trì, không tự viết. Thêm thư viện mới phải hỏi trước ([[Công cụ AI - Quy tắc cho AI]]).

| Việc | Laravel | Python / Django | Node |
|---|---|---|---|
| Đăng nhập, phiên | Starter kit, Fortify, Sanctum | django-allauth | Auth.js |
| Phân quyền | Policy / Gate; spatie/laravel-permission | Quyền có sẵn của Django; django-guardian (theo bản ghi) | CASL |
| Kho file (S3…) | `Storage` (Flysystem) | django-storages | `@aws-sdk/client-s3` |
| Mail | Mail, Notification | `django.core.mail` | Nodemailer |
| Lịch sử thao tác | spatie/laravel-activitylog | django-simple-history | Tự ghi bảng audit |
| Hàng đợi | Queue | Celery | BullMQ |

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Cấu trúc thư mục | Theo framework + thư mục cụm tính năng | Dự án đã có cấu trúc → theo dự án | Repo, `AGENTS.md` |
| Thành phần dựng ngay từ đầu | Xử lý lỗi + khung phản hồi + giao dịch + mã request; lớp cấu hình; API client chung | Prototype bỏ đi sau vài tuần → chỉ API client | Repo |
| Máy chặn import sai ranh giới | Tắt | Nhóm > 2 người, hoặc AI hay import sai cụm → bật [[#Công cụ]] | Cấu hình lint |
| Thư viện cho việc hay gặp | Bảng [[#Dùng thư viện có sẵn]] | Công ty có thư viện / dịch vụ chuẩn riêng | Quy ước nhóm |

## Bẫy

- Ép mọi nghiệp vụ qua một lớp riêng vì tài liệu nói vậy, trái cách framework đang làm → code lạ với cả nhóm.
- AI "dời ra dùng chung cho dễ dùng lại" khi mới một chỗ dùng, hoặc import ngược từ tính năng vào phần dùng chung.
- Gộp hai hàm giống công thức nhưng khác nghĩa → sửa một chỗ hỏng chỗ kia.
- Không có khung phản hồi / xử lý lỗi chung từ đầu → mỗi API một dạng lỗi, giao diện phải xử lý từng kiểu; sửa về sau tốn hơn dựng ngay.

## Công cụ

- Chặn import sai ranh giới: eslint-plugin-boundaries hoặc luật `no-restricted-imports` (JS / TS), deptrac (PHP), import-linter (Python).

## Nguồn

- [Laravel — Configuration](https://laravel.com/docs/configuration)
- [pydantic-settings](https://docs.pydantic.dev/latest/concepts/pydantic_settings/)
- [deptrac](https://github.com/deptrac/deptrac)
- [import-linter](https://import-linter.readthedocs.io/)
