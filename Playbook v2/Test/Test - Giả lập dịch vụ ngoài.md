---
chu_de: test-gia-lap-dich-vu-ngoai
cap_nhat: 2026-12-04
---
# Test - Giả lập dịch vụ ngoài

## Mô tả

**Tác dụng:** test không gọi dịch vụ thật (API bên thứ ba, mail, AWS, thanh toán) mà vẫn kiểm được code xử lý đúng khi dịch vụ thành công, lỗi, chậm hoặc trả dữ liệu lạ.

**Dùng khi:** code gọi API / SDK bên ngoài, gửi mail, dùng S3 / SQS, nhận webhook; viết test cho các ca đó. Điều code phải làm đúng (timeout, thử lại, khoá chống lặp, webhook): [[Review danh mục - Tin cậy và vận hành#Dịch vụ ngoài]].

## Quy ước

### Chọn cách giả lập

| Cách | Là gì | Dùng khi |
|---|---|---|
| Fake của framework | Bản thay có sẵn: Laravel `Http::fake`, `Mail::fake`, `Storage::fake`, `Queue::fake`; Django email backend `locmem` | Test đơn vị / tích hợp trong framework; nhanh nhất |
| Chặn HTTP trong tiến trình | MSW (Node), respx (httpx) / responses (requests) cho Python | Code gọi HTTP qua client thường; cần kiểm request gửi đi đúng |
| Máy chủ giả | Tiến trình riêng trả phản hồi định sẵn: WireMock (HTTP), Moto (AWS), Mailpit (SMTP) | Test đầu-cuối (app chạy tiến trình khác); SDK khó chặn; nhiều dịch vụ / ngôn ngữ dùng chung |
| Proxy gây lỗi mạng | Toxiproxy: chèn độ trễ, cắt kết nối giữa app và dịch vụ | Kiểm timeout, thử lại ở tầng mạng thật |
| Sandbox của nhà cung cấp | Môi trường thử do bên cung cấp chạy (cổng thanh toán…) | Kiểm định kỳ hoặc kiểm tay hợp đồng với bên thật; không dùng trong test mỗi PR |
| Mock đối tượng | Thay một class / hàm bằng đối tượng ghi lại lời gọi | Chỉ ở ranh giới: lớp bọc dịch vụ ngoài. Không mock code của mình |

- Code gọi dịch vụ ngoài qua **một lớp bọc** của dự án (client / adapter). Test nghiệp vụ thay lớp bọc; test của chính lớp bọc chặn ở tầng HTTP.
- **Chặn mọi request ra ngoài không được khai báo**: test fail ngay thay vì âm thầm gọi thật.
- Phản hồi giả lấy từ phản hồi thật hoặc tài liệu của nhà cung cấp, lưu ở `tests/fixtures/`, đã bỏ dữ liệu thật và bí mật. Nhà cung cấp đổi API → cập nhật fixture trong cùng PR.
- Test không dùng thông tin đăng nhập thật. Biến môi trường của test trỏ tới máy giả (`AWS_ENDPOINT_URL`, `MAIL_HOST`).

### Ca phải giả lập

Mỗi dịch vụ ngoài có test cho:

| Ca | Giả lập bằng |
|---|---|
| Thành công | Phản hồi mẫu |
| Lỗi phía họ: 500, 503 | Mã trạng thái |
| Bị giới hạn: 429 kèm `Retry-After` | Mã trạng thái + header |
| Lỗi do mình gửi sai / hết hạn token: 400, 401, 404 | Mã trạng thái |
| Chậm quá thời hạn chờ | Độ trễ dài hơn timeout của code |
| Mất kết nối | Lỗi mạng của công cụ giả lập |
| Dữ liệu lạ: thiếu trường, sai kiểu, rỗng, rất lớn | Body sửa từ phản hồi mẫu |
| Lần đầu lỗi, lần sau thành công (thử lại) | Chuỗi phản hồi theo thứ tự |

Webhook nhận vào: thêm ca chữ ký sai, quá hạn, gửi trùng.

### Mail, file, hàng đợi, AWS

- **Mail**: test tích hợp dùng fake của framework, assert người nhận, tiêu đề, nội dung chính. Test đầu-cuối cần link xác nhận / mã OTP → đọc mail từ Mailpit qua API (xoá hộp thư trước mỗi test, tìm theo người nhận).
- **S3, SQS, SSM**: Moto, cùng cách với sandbox ([[Deploy - Môi trường và sandbox#compose.sandbox.yaml]]): server mode cho mọi ngôn ngữ qua `AWS_ENDPOINT_URL`; Python có thêm decorator `@mock_aws`.
- **Lưu file**: `Storage::fake()` hoặc thư mục tạm; không ghi vào bucket thật.
- **Hàng đợi**: test nghiệp vụ assert việc đã được đẩy vào hàng đợi; test của việc nền gọi thẳng handler ([[Test - Chiến lược và mức kiểm thử#Chọn mức theo việc của code]]).

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Chặn request không khai báo | Bật | — | Repo |
| Giả lập HTTP | Fake của framework; MSW (Node); respx / responses (Python) | Test đầu-cuối, hoặc nhiều dịch vụ dùng chung bản giả → WireMock | Repo |
| Giả lập AWS | Moto ([[Deploy - Môi trường và sandbox#Tuỳ chọn áp dụng]]: *Giả lập AWS*) | — | Repo |
| Mail | Fake của framework; Mailpit cho test đầu-cuối | — | Repo |
| Giả lập lỗi mạng bằng Toxiproxy | Không | Dịch vụ quan trọng, logic timeout / thử lại phức tạp | Repo |
| Kiểm định kỳ với sandbox nhà cung cấp | Không | Thanh toán, dịch vụ hay đổi API → job định kỳ, chạy sau khi xác nhận ([[Test - Ca kiểm cho một việc#Ca cần xác nhận trước khi chạy]]) | CI |

## Thiết lập

### Laravel

```php
// tests/TestCase.php
protected function setUp(): void
{
    parent::setUp();
    Http::preventStrayRequests();   // request không khai báo → ném lỗi, không gọi thật
}
```

```php
// Lần đầu 503, lần sau thành công
Http::fake([
    'api.example.com/*' => Http::sequence()
        ->pushStatus(503)
        ->push(['id' => 'ord_1', 'status' => 'paid'], 200),
]);

// Mất kết nối
Http::fake(['api.example.com/*' => Http::failedConnection()]);
```

### Node (MSW + Vitest)

```ts
// tests/setup/msw.ts — khai báo trong setupFiles của vitest.config
import { setupServer } from 'msw/node';
import { http, HttpResponse } from 'msw';

export const server = setupServer(
  http.get('https://api.example.com/orders/:id', () =>
    HttpResponse.json({ id: 'ord_1', status: 'paid' })),
);

// MSW 2.x: onUnhandledRequest. Tài liệu bản mới ghi onUnhandledFrame — đối chiếu bản đang cài
beforeAll(() => server.listen({ onUnhandledRequest: 'error' }));
afterEach(() => server.resetHandlers());   // bỏ handler riêng của từng test
afterAll(() => server.close());
```

```ts
// Trong một test: thay phản hồi cho ca lỗi
import { http, HttpResponse, delay } from 'msw';

server.use(http.get('https://api.example.com/orders/:id',
  () => new HttpResponse(null, { status: 503 })));

server.use(http.get('https://api.example.com/orders/:id',
  () => HttpResponse.error()));                          // mất kết nối

server.use(http.get('https://api.example.com/orders/:id',
  async () => { await delay(10_000); return HttpResponse.json({}); }));  // chậm hơn timeout
```

### Python (respx)

respx mặc định báo lỗi khi có request chưa khai báo.

```python
import httpx
import respx

@respx.mock
def test_thu_lai_khi_503():
    respx.get("https://api.example.com/orders/1").mock(side_effect=[
        httpx.Response(503),
        httpx.Response(200, json={"id": "1", "status": "paid"}),
    ])
    ...

@respx.mock
def test_het_thoi_gian_cho():
    respx.get("https://api.example.com/orders/1").mock(side_effect=httpx.ConnectTimeout)
    ...
```

Test đơn vị chặn mọi kết nối mạng: pytest-socket, chạy `pytest --disable-socket`.

### Máy chủ giả WireMock

Dùng khi app chạy ở tiến trình khác (test đầu-cuối). Thêm vào compose của test, app trỏ URL dịch vụ sang `http://wiremock:8080`.

```yaml
  wiremock:
    image: wiremock/wiremock:<phiên bản>
    volumes: ["./tests/wiremock:/home/wiremock"]   # mappings/*.json, __files/
```

```json
{
  "request": { "method": "GET", "urlPathPattern": "/orders/.*" },
  "response": { "status": 200, "fixedDelayMilliseconds": 10000, "jsonBody": { "id": "ord_1" } }
}
```

Mất kết nối: `"response": { "fault": "CONNECTION_RESET_BY_PEER" }`.

## Bẫy

- Phản hồi giả tự nghĩ ra, không lấy từ tài liệu / phản hồi thật → test qua, gọi thật thì lệch tên trường.
- Chỉ giả lập ca thành công → code thử lại, timeout chưa từng chạy.
- Quên chặn request không khai báo → một test âm thầm gọi API thật, tốn phí hoặc gửi mail thật.
- Mock SDK theo từng hàm nội bộ → nâng phiên bản SDK là test hỏng dù code vẫn đúng; chặn ở tầng HTTP / máy chủ giả bền hơn.

## Công cụ

- HTTP: MSW (Node), respx, responses (Python), Laravel `Http::fake`, WireMock (mọi ngôn ngữ).
- AWS: Moto. Mail: Mailpit, fake mail của framework.
- Lỗi mạng: Toxiproxy. Chặn mạng trong test Python: pytest-socket.

## Nguồn

- [MSW — setupServer](https://mswjs.io/docs/api/setup-server/listen)
- [Laravel — HTTP Client: Testing](https://laravel.com/docs/12.x/http-client#testing)
- [respx](https://lundberg.github.io/respx/)
- [WireMock — Simulating Faults](https://wiremock.org/docs/simulating-faults/)
- [Moto — Getting Started](https://docs.getmoto.org/en/latest/docs/getting_started.html), [Server Mode](https://docs.getmoto.org/en/latest/docs/server_mode.html)
- [Mailpit — API v1](https://mailpit.axllent.org/docs/api-v1/)
- [Toxiproxy](https://github.com/Shopify/toxiproxy)
