---
chu_de: coding-giai-phap-cache-dich-vu-ngoai
cap_nhat: 2026-12-04
---
# Coding giải pháp - Cache, hiệu năng và dịch vụ ngoài

## Mô tả

**Tác dụng:** cache đúng chỗ và xoá đúng lúc; hai người ghi cùng lúc không làm sai dữ liệu; dịch vụ ngoài chậm / lỗi / trả dữ liệu lạ không kéo sập hệ thống. Mỗi dịch vụ ngoài có một lớp bọc dùng chung ([[Coding - Chia lớp và phần dùng chung#Thành phần định nghĩa một lần]]).

**Dùng khi:** trang / API chậm có số đo; thêm cache; tính năng tồn kho, số dư, sửa chung một bản ghi; tích hợp API bên thứ ba, mail, thanh toán. Review soi ở [[Review hiệu năng - Cache]], [[Review hiệu năng - Truy vấn, xử lý và chịu tải]], [[Review danh mục - Tin cậy và vận hành#Dịch vụ ngoài]], [[Review đúng chức năng - Bất đồng bộ và đồng thời]].

## Quy ước

### Hiệu năng

- **Đo trước, tối ưu sau**: không thêm cache, hàng đợi, search engine khi chưa có số đo cho thấy cần.
- Thứ tự sửa: truy vấn (index, N+1, phân trang: [[Coding - DB#Truy vấn]]) → việc lâu sang việc nền ([[Coding giải pháp - Việc nền và dữ liệu dở dang]]) → cache.
- File tĩnh, ảnh phục vụ qua kho file / CDN, không qua ứng dụng.
- API nặng chạy test tải trước khi phát hành, ghi kết quả.

### Cache

- Chỉ cho dữ liệu **đọc nhiều, đổi ít**; luôn có thời hạn.
- Khoá có tiền tố cụm + phiên bản dạng dữ liệu: `article:v2:{id}` → đổi dạng chỉ cần tăng phiên bản.
- Xoá cache ở **lớp nghiệp vụ** ngay sau khi ghi thành công (sau commit), ở một hàm cho mỗi loại dữ liệu; không rải lệnh xoá ở controller.
- Quyền, trạng thái tài khoản: không cache, hoặc cache rất ngắn và xoá khi sửa / khoá tài khoản.
- Nhiều request cùng tính lại khi cache hết hạn → khoá tính lại hoặc trả bản cũ trong lúc tính bản mới; thời hạn lệch ngẫu nhiên.
- Cache dừng → hệ thống chậm đi chứ không sập; ghi rõ phần phụ thuộc cứng vào Redis (phiên, hàng đợi).

### Đồng thời

| Tình huống | Làm |
|---|---|
| Hai người sửa cùng bản ghi | Kiểm phiên bản (cột `version` hoặc `updated_at` gửi kèm khi sửa); lệch → 409 + nút tải bản mới |
| Trừ tồn kho, số dư | Cập nhật nguyên tử có điều kiện (`UPDATE … SET stock = stock - :n WHERE id = :id AND stock >= :n`), kiểm số dòng bị đổi; hoặc khoá dòng (`SELECT … FOR UPDATE`) |
| Không được trùng | Unique ở DB; bắt lỗi vi phạm unique → 409 |
| Bấm gửi hai lần, mạng gửi lại | Giao diện khoá nút; thao tác quan trọng (tạo đơn, thanh toán) nhận **mã chống trùng** (`Idempotency-Key`), server lưu kết quả theo mã và trả lại kết quả cũ khi gặp lại |

### Gọi dịch vụ ngoài

- Thời hạn chờ kết nối (~3 s) và đọc (~10 s); không dùng mặc định "chờ mãi".
- Thử lại chỉ lỗi tạm thời (mạng, 5xx, 429 theo `Retry-After`), chờ tăng dần + ngẫu nhiên, tối đa 3 lần. Không thử lại 4xx.
- Thao tác ghi ở bên ngoài (thanh toán, gửi mail, tạo đơn) khi thử lại gửi kèm mã chống trùng nếu dịch vụ hỗ trợ.
- Kiểm dạng dữ liệu trả về bằng schema như kiểm đầu vào người dùng; thiếu trường, sai kiểu → lỗi rõ, không lan vào DB.
- Lỗi → 502 / 503 với câu chung; chạy tiếp với tính năng giảm bớt khi được. Lỗi kéo dài → ngắt mạch (tạm ngừng gọi một lúc).
- Không gọi dịch vụ ngoài trong giao dịch DB.
- Log đích, thời gian, kết quả, số lần thử; không log khoá API, dữ liệu cá nhân ([[Coding - Lỗi, log và phản hồi API#Log]]).
- Test bằng giả lập, có ca hết giờ chờ và kết quả lạ ([[Test - Giả lập dịch vụ ngoài]]).

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Kho cache | Redis | Một máy, ít dữ liệu → cache của framework trên file / bộ nhớ | Cấu hình cache |
| Chống ghi đè khi sửa chung | Kiểm phiên bản (khoá lạc quan) | Thao tác ngắn, tranh chấp cao (tồn kho) → khoá dòng / cập nhật nguyên tử | Lớp nghiệp vụ |
| Mã chống trùng | Chỉ thao tác tạo đơn, thanh toán, gửi ra ngoài | — | Lớp cắt ngang |
| Ngắt mạch | Không | Dịch vụ ngoài hay lỗi kéo dài, gọi nhiều | Lớp bọc dịch vụ |

## Thiết lập

| Việc | Laravel | Python | Node |
|---|---|---|---|
| Thời hạn chờ + thử lại | `Http::connectTimeout(3)->timeout(10)->retry(3, 200, $when)` | httpx `Timeout(10, connect=3)` + tenacity | `fetch` + `AbortSignal.timeout(10_000)`; p-retry |
| Chống tính lại cùng lúc | `Cache::flexible()` (trả bản cũ khi đang tính), `Cache::lock()` | Khoá Redis (`redis-py` `lock`) | Khoá Redis (redlock) |
| Ngắt mạch | Tự viết đếm lỗi trong cache | pybreaker | opossum |
| Kiểm dữ liệu trả về | Validator trên mảng phản hồi | pydantic model | zod `safeParse` |

Tên API theo tài liệu chính thức, **chưa chạy thử** trên dự án thật.

## Bẫy

- Cache thông tin quyền lâu → người bị khoá vẫn dùng được trong thời gian cache.
- Xoá cache trước khi commit → request khác đọc DB cũ và ghi lại cache cũ.
- Quên xoá cache khi bảng con / bảng trung gian đổi → dữ liệu cũ hiện mãi tới hết hạn.
- Thử lại mọi lỗi kể cả 4xx → nhân lỗi, bị dịch vụ ngoài chặn.
- Gọi dịch vụ ngoài trong giao dịch DB → giữ khoá DB trong lúc chờ mạng.
- Kiểm phiên bản bằng `updated_at` độ chính xác giây → hai lần sửa trong cùng giây không phát hiện được; dùng cột `version` số nguyên.

## Nguồn

- [Laravel — HTTP Client](https://laravel.com/docs/http-client), [Cache](https://laravel.com/docs/cache)
- [IETF draft — The Idempotency-Key HTTP Header Field](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/)
- [AWS Builders' Library — Timeouts, retries and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [Martin Fowler — Circuit Breaker](https://martinfowler.com/bliki/CircuitBreaker.html)
