---
chu_de: coding-loi-log-phan-hoi
cap_nhat: 2026-12-04
---
# Coding - Lỗi, log và phản hồi API

## Mô tả

**Tác dụng:** mọi API trả cùng một khung, lỗi đúng mã HTTP, request ghi chạy trong giao dịch, log tra được từ một mã người dùng báo. Bốn thứ này dựng **một lần** ở lớp dùng chung ([[Coding - Chia lớp và phần dùng chung#Thành phần định nghĩa một lần]]), tính năng chỉ ném lỗi và ghi sự kiện.

**Dùng khi:** bắt đầu dự án; thêm loại lỗi, sự kiện log; viết API mới. Dự án đã có khung thì theo dự án, ghi đường dẫn vào `AGENTS.md`. Review soi ở [[Review danh mục - Tin cậy và vận hành]], [[Review dữ liệu - Toàn vẹn, xoá và sao lưu#Ràng buộc và giao dịch]].

## Quy ước

### Khung phản hồi

Một lớp dùng chung bọc mọi phản hồi, kể cả lỗi framework tự ném (401, 404, 429, 500); controller không tự dựng khung.


```json
{
  "data": null,
  "meta": null,
  "error": {
    "status": 422,
    "code": "VALIDATION_FAILED",
    "message": "Dữ liệu không hợp lệ",
    "fields": { "email": [ { "code": "validation.max", "message": "Email tối đa 254 ký tự", "params": { "max": 254 } } ] },
    "trace_id": "01JC9W4K6R…"
  }
}
```

| Trường | Quy ước |
|---|---|
| `data` | Luôn có; `null` khi lỗi; danh sách luôn là mảng |
| `meta` | Phân trang, thông tin phụ; `null` nếu không có |
| `error` | `null` khi thành công → client chỉ cần `if (res.error)` |
| `error.status` | Trùng mã HTTP |
| `error.code` | Mã chữ ổn định (`EMAIL_TAKEN`) trong danh sách hằng ([[Coding - Dùng chung giữa FE và BE#Hằng số và enum]]); client rẽ nhánh theo mã, không so câu chữ |
| `error.message` | Câu cho người dùng, đã dịch theo ngôn ngữ của request |
| `error.fields` | **Luôn** là object → mảng `{code, message, params}`; không lúc chuỗi lúc mảng |
| `error.trace_id` | Trùng mã request trong log |

Hai loại mã: `error.code` là loại lỗi của cả request (viết hoa, client rẽ nhánh theo nó); `fields[].code` là khoá thông báo của từng trường (`validation.max`, client dịch theo nó). Lỗi nghiệp vụ không gắn trường chỉ có `error.code` + `error.message`.

Đặc tả API mô tả đúng khung này, kể cả phản hồi lỗi; client dùng kiểu sinh từ đặc tả ([[Coding - Dùng chung giữa FE và BE#Sinh từ đặc tả API]]).

### Mã HTTP và phân loại lỗi

Một **lớp lỗi nghiệp vụ gốc** mang mã HTTP, mã lỗi, khoá thông báo + tham số, có ghi log không. Mỗi lỗi nghiệp vụ là một lớp con nhỏ. Một bộ xử lý lỗi tập trung đổi mọi ngoại lệ thành khung trên.

| Loại | HTTP | Log | Người dùng thấy |
|---|---|---|---|
| Request sai dạng (JSON hỏng, thiếu header) | 400 | Không | Câu chung |
| Dữ liệu nhập sai luật validate | 422 | Không | Lỗi từng trường |
| Vi phạm quy tắc nghiệp vụ | 422 | `info` | Câu theo mã lỗi |
| Xung đột: đã tồn tại, bị người khác sửa, trạng thái không cho phép | 409 | `info` | Câu theo mã lỗi |
| Chưa đăng nhập / phiên hết hạn | 401 | Không | Đăng nhập lại |
| Đã đăng nhập, không có quyền | 403 | `warning` | Câu chung |
| Không tìm thấy, hoặc không được biết là có | 404 | Không | Câu chung, không lộ tên bảng / lớp |
| Thiếu / sai mã CSRF (dùng cookie) | 419 | Không | Tải lại trang |
| Quá giới hạn tần suất | 429 + `Retry-After` | Không | Thời gian chờ |
| Dịch vụ ngoài lỗi / bảo trì / hết giờ chờ | 502 / 503 / 504 | `error` | Thử lại sau |
| Lỗi hệ thống | 500 | `error` kèm stack | Câu chung + `trace_id`; không SQL, đường dẫn, stack, tên máy |

- Thành công: 200 đọc / sửa, 201 tạo, 202 đã nhận và xử lý nền.
- Lỗi nghiệp vụ **không bao giờ** 500: giám sát báo động nhầm, client tưởng server hỏng.
- Service báo thất bại bằng **ném lỗi**, không trả `false` / `null`.
- Ném lại lỗi giữ lỗi gốc (`cause`, `raise … from e`); một lỗi chỉ log một lần, ở bộ xử lý chung.

### Giao dịch

- Request **ghi** chạy trong một giao dịch mở ở lớp cắt ngang; request đọc không mở.
- Có ngoại lệ **hoặc** phản hồi ≥ 400 → rollback; còn lại → commit.
- Một giao dịch ngoài cùng; service lồng nhau không tự mở thêm nếu không cần.

| Tình huống | Làm |
|---|---|
| Ghi nhật ký đăng nhập sai / audit mà request lỗi | Route đó không bọc giao dịch, hoặc ghi qua kết nối riêng; không thì rollback mất luôn dòng nhật ký |
| Gửi mail, đẩy việc nền, phát sự kiện | Chạy **sau commit** |
| Lưu file vào kho rồi DB lỗi | Dọn file trong nhánh lỗi, hoặc việc dọn định kỳ ([[Coding giải pháp - Upload và kho file]]) |
| Nhập hàng loạt | Chia lô, mỗi lô một giao dịch, chạy nền |
| Đọc rồi ghi theo giá trị vừa đọc (tồn kho, số dư) | Khoá dòng khi đọc, cập nhật nguyên tử (`SET stock = stock - 1 WHERE stock >= 1`), hoặc kiểm phiên bản → 409 |

### Log

Log có cấu trúc (JSON), gom về một nơi tra cứu. Mã request sinh ở lớp cắt ngang, trả trong header `X-Request-Id` và `error.trace_id`, gắn vào mọi dòng log của request (kể cả việc nền do request đó đẩy).

| Mức | Khi |
|---|---|
| `debug` | Gỡ lỗi; tắt ở production |
| `info` | Sự kiện nghiệp vụ: tạo đơn, đăng nhập, việc nền xong |
| `warning` | Bất thường tự xử được: thử lại, bị từ chối quyền, dữ liệu lạ từ bên thứ ba |
| `error` | Một thao tác thất bại cần người xem |
| `critical` | Chức năng chính hỏng: mất DB, hàng đợi dừng |

Trường mỗi dòng: `timestamp` (UTC, ISO 8601), `level`, `event`, `message`, `trace_id`, `user_id` (id, không email), `entity` + `entity_id` khi có; thêm `duration_ms` cho gọi ngoài / việc nền / truy vấn chậm, `error.class` + `error.code` cho lỗi.

- `event` là mã ổn định `<cụm>.<hành động>[_<kết quả>]` (`order.created`, `auth.login_failed`), nằm trong danh sách hằng như mã lỗi → lọc, đếm được.
- Lớp cắt ngang: một dòng mỗi request (route, mã HTTP, thời gian). Gọi ngoài: đích, thời gian, kết quả, số lần thử. Việc nền: bắt đầu, xong, thất bại. Lỗi 4xx log theo cột Log của bảng phân loại.
- **Không bao giờ log** mật khẩu, token, cookie phiên, khoá API, số thẻ, body upload; dữ liệu cá nhân che bớt (`a***@gmail.com`). Lọc tự động các khoá `password`, `token`, `secret`, `authorization`, `cookie` trước khi ghi.

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Dạng khung | Khung `{data, meta, error}` ở trên | API công khai cho bên ngoài → RFC 9457 Problem Details (`application/problem+json`) | Lớp bọc phản hồi, đặc tả API |
| Thành công không có nội dung | 200 + `data: null` (khung luôn giống nhau) | Nhóm muốn đúng chuẩn HTTP → 204 | Lớp bọc phản hồi |
| Giao dịch theo request | Bật cho request ghi | Phần lớn ghi qua việc nền / nhiều nguồn ngoài → giao dịch trong service | Lớp cắt ngang |
| Nơi gom log | Công cụ log của nền tảng đang dùng | Nhiều dịch vụ → thêm OpenTelemetry, `trace_id` theo `traceparent` | Cấu hình log |

## Thiết lập

Chỗ gắn vào framework. Tên API theo tài liệu chính thức, **chưa chạy thử** trên dự án thật.

| Việc | Laravel | Django / DRF · FastAPI | Node (Express / NestJS) |
|---|---|---|---|
| Bộ xử lý lỗi tập trung | `withExceptions()` trong `bootstrap/app.php`; hoặc `render()` trên lớp lỗi gốc | `REST_FRAMEWORK['EXCEPTION_HANDLER']` · `@app.exception_handler(DomainError)` | Middleware lỗi `(err, req, res, next)` · `ExceptionFilter` |
| Chạy sau commit | `DB::afterCommit()`; queue `'after_commit' => true` | `transaction.on_commit()` | Gọi sau khi `await` giao dịch xong |
| Log JSON | Kênh log với `'formatter' => Monolog\Formatter\JsonFormatter::class` | structlog | pino |
| Gắn `trace_id` vào mọi dòng | `Context::add('trace_id', …)` trong middleware | `contextvars` + processor của structlog | `pino-http` (`genReqId`) + `AsyncLocalStorage` |

Lớp lỗi gốc, phác thảo PHP:

```php
abstract class DomainError extends RuntimeException
{
    abstract public function httpStatus(): int;     // 409, 422…
    abstract public function errorCode(): string;   // 'ORDER_ALREADY_PAID'
    public function messageParams(): array { return []; }
    public function shouldLog(): bool { return false; }
}
```

## Bẫy

- Lỗi nghiệp vụ ném bằng ngoại lệ chung (`LogicException`, `Error`) → mặc định ra 500.
- Framework bọc ngoại lệ gốc vào ngoại lệ HTTP chung trước khi tới bộ xử lý → mất mã gốc. Kiểm cả nguyên nhân gốc.
- Thông báo mặc định của framework lộ tên lớp / bảng ("No query results for model …") → thay câu chung.
- Gửi sai kiểu (mảng thay chuỗi) làm sập xử lý → 500. Validate kiểu trước mọi xử lý ([[Coding - Validate]]).
- Lỗi do proxy trả (413 file quá lớn, 502, 504) không đi qua khung → client phải xử lý cả phản hồi không phải JSON.
- Django `ATOMIC_REQUESTS` chỉ rollback khi có ngoại lệ, không rollback khi view trả 4xx.
- Log lỗi ở tầng dưới rồi ném lên bộ xử lý chung log lần nữa → một lỗi thành nhiều dòng, đếm sai.

## Nguồn

- [RFC 9457 — Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457)
- [Laravel — Error Handling](https://laravel.com/docs/errors), [Laravel — Context](https://laravel.com/docs/context)
- [Django REST framework — Exceptions](https://www.django-rest-framework.org/api-guide/exceptions/)
- [Django — Database transactions](https://docs.djangoproject.com/en/stable/topics/db/transactions/)
- [OWASP — Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [structlog](https://www.structlog.org/), [pino](https://getpino.io/)
