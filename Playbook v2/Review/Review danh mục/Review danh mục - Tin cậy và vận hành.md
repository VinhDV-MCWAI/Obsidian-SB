---
chu_de: review-danh-muc-tin-cay-van-hanh
cap_nhat: 2026-12-03
---
# Review danh mục - Tin cậy và vận hành

## Mô tả

**Tác dụng:** khi có sự cố (dịch vụ ngoài lỗi / chậm, việc nền thất bại, dữ liệu bất thường), hệ thống báo đúng nguồn lỗi, không mất việc, không treo, và nhóm có đủ log / cảnh báo để biết và điều tra. Tương ứng đặc tính tin cậy (reliability) của ISO/IEC 25010.

**Dùng khi:** thay đổi chạm tới xử lý lỗi, gọi dịch vụ ngoài, webhook, việc nền, lịch chạy, log, theo dõi, health check.

Nơi khác:

- Lộ dữ liệu nhạy cảm qua log / lỗi: [[Review bảo mật - Bí mật, cấu hình và thư viện#Bí mật và dữ liệu nhạy cảm]].
- Giao diện khi request lỗi / quá thời gian: [[Review danh mục - Trình duyệt và thiết bị#Mạng chậm, mất mạng]].
- Thử lại / việc nền chạy lại không làm hai lần một việc: [[Review đúng chức năng - Bất đồng bộ và đồng thời#Thao tác lặp]].
- Không còn lệnh in debug: [[Review mã nguồn - Code thừa, xoá và thêm đủ]].

## Quy ước

- Tách ba nguồn lỗi:
  - **Người dùng** (đầu vào sai, không có quyền): mã 4xx, thông báo nói cách sửa.
  - **Hệ thống mình**: mã 5xx, ghi log mức lỗi.
  - **Dịch vụ ngoài**: 502 / 503 / 504, báo tạm thời không dùng được.
  - Lỗi của dịch vụ ngoài không được hiện thành lỗi đầu vào của người dùng.
- Mọi lệnh gọi ra ngoài có **thời hạn chờ**; mọi việc có thể thất bại có **nơi đến khi thất bại** (báo người dùng, hàng lỗi, cảnh báo).

## Checklist

### Xử lý lỗi

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Không có `catch` rỗng, không bắt mọi lỗi chỉ để "chạy được" | Mọi | Tự động một phần: ESLint `no-empty`, Ruff `E722` / `BLE001` / `S110`; AI review phần còn lại | Cần xem cảnh báo | Lúc gõ; CI; Review AI | `try` / `catch` |
| Ném lại lỗi giữ lỗi gốc (`new Error(msg, { cause })`, `raise … from e`) | Mọi | Tự động một phần: Ruff `B904`; AI review | Cần xem cảnh báo | CI; Review AI | Bắt rồi ném lại lỗi |
| Tầng dưới lỗi thì tầng trên không trả "thành công" | Mọi | AI review; test ca lỗi | Chắc chắn khi có test; không thì Có căn cứ | Review AI | Hàm trả kết quả, gọi tầng dưới |
| Lỗi dùng cơ chế chung của dự án (loại ngoại lệ, mã lỗi, dạng phản hồi lỗi, ví dụ Problem Details RFC 9457); mã HTTP đúng nguồn lỗi | API | AI review; test mã lỗi | Chắc chắn khi có test; không thì Có căn cứ | Review AI | Lỗi mới, API mới |
| Lỗi không bắt được có nơi xử lý chung: trình xử lý lỗi toàn cục của framework, `unhandledrejection`, error boundary của giao diện | API, Web, Extension | AI review | Có căn cứ | Review AI | Điểm vào ứng dụng, trang mới |
| Thông báo cho người dùng rõ, nói việc cần làm, đi qua đa ngôn ngữ | Web, API | Review thủ công | Cần người | Review PR | Thông báo lỗi mới |

### Dịch vụ ngoài

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Gọi dịch vụ ngoài có thời hạn chờ (kết nối và đọc); không dùng mặc định "chờ mãi" của thư viện | API, Service, Bên thứ ba | AI review | Có căn cứ | Review AI | Gọi HTTP, SDK dịch vụ ngoài |
| Thử lại có giới hạn số lần, giãn cách tăng dần kèm ngẫu nhiên; chỉ thử lại lỗi tạm thời (timeout, 429, 503 — theo `Retry-After`) và thao tác lặp lại an toàn | API, Service, Bên thứ ba | AI review | Có căn cứ | Review AI | Thử lại |
| Thao tác ghi ở dịch vụ ngoài (thanh toán, gửi mail, tạo đơn) khi thử lại gửi kèm khoá chống lặp (idempotency key) nếu dịch vụ hỗ trợ | API, Bên thứ ba | AI review | Có căn cứ | Review AI | Gọi API ghi của bên thứ ba |
| Dịch vụ ngoài lỗi kéo dài không kéo sập luồng chính: ngắt mạch (circuit breaker), chạy chế độ giảm chức năng, hoặc đưa vào hàng đợi chạy sau | API, Service | AI review; review thủ công thiết kế | Cần người | Review PR | Phụ thuộc mới vào dịch vụ ngoài |
| Đã thử dịch vụ ngoài lỗi, chậm, trả dữ liệu bất thường (thiếu trường, sai kiểu, rỗng) | API, Service, Bên thứ ba | Test với máy chủ giả (WireMock, MSW, Playwright `page.route`); giả lập chậm (Toxiproxy) | Chắc chắn khi có test | CI | Tích hợp dịch vụ ngoài |
| Webhook nhận vào: kiểm chữ ký và thời điểm gửi (chống phát lại); nhận trùng không xử lý hai lần; trả 2xx nhanh rồi xử lý ở việc nền | API, Bên thứ ba | AI review; test | Chắc chắn khi có test; không thì Có căn cứ | CI; Review AI | Endpoint webhook |

### Việc nền và lịch chạy

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Thất bại hết lượt thử thì vào hàng lỗi / bảng việc lỗi, có cảnh báo và cách chạy lại | Service | AI review cấu hình hàng đợi | Có căn cứ | Review AI | Việc nền mới |
| Việc nền có thời hạn chạy; thời hạn nhỏ hơn thời gian hàng đợi giữ việc (visibility timeout), để việc không bị giao cho worker thứ hai khi đang chạy | Service, Hạ tầng | AI review cấu hình | Có căn cứ | Review AI | Việc nền chạy lâu, cấu hình hàng đợi |
| Lịch chạy không chồng lần (lần trước chưa xong thì lần sau không chạy) và chỉ chạy trên một máy khi có nhiều máy | Service | AI review: `withoutOverlapping` / `onOneServer` (Laravel), khoá phân tán | Có căn cứ | Review AI | Lịch chạy (cron, scheduler) |
| Payload việc nền nhỏ (truyền id, đọc lại dữ liệu khi chạy), không mang dữ liệu đã cũ | Service | AI review | Có căn cứ | Review AI | Việc nền mới |
| Dừng worker / deploy không cắt ngang việc đang chạy (xử lý `SIGTERM`, chờ việc xong hoặc trả việc về hàng đợi) | Service, Hạ tầng | AI review; kiểm thử thủ công khi deploy | Cần người | Review PR | Worker, cấu hình deploy |

### Log và theo dõi

| Kiểm tra | Hồ sơ | Cách kiểm | Mức | Bước chính | Khi thay đổi chạm |
|---|---|---|---|---|---|
| Mức log đúng: lỗi cần xử lý / cảnh báo / thông tin; lỗi người dùng (4xx) không ghi mức lỗi | Mọi | AI review | Có căn cứ | Review AI | Ghi log |
| Log có ngữ cảnh để lần theo: mã request / mã liên kết đi qua các dịch vụ, mã bản ghi, người dùng (dạng id) | API, Service | AI review | Có căn cứ | Review AI | Ghi log, gọi giữa dịch vụ |
| Log có cấu trúc (JSON, trường cố định) theo quy ước dự án; không ghi log trong vòng lặp nóng | API, Service | AI review | Có căn cứ | Review AI | Ghi log |
| Lỗi được gửi tới công cụ theo dõi lỗi (Sentry…) kèm phiên bản phát hành | API, Web, Service | AI review cấu hình | Có căn cứ | Review AI | Cấu hình theo dõi lỗi, điểm vào ứng dụng |
| Thao tác quan trọng (đổi quyền, xoá, thanh toán, đổi cấu hình) có nhật ký kiểm toán: ai, làm gì, lúc nào, trên bản ghi nào | API | AI review | Có căn cứ | Review AI | Thao tác quản trị, thao tác nhạy cảm |
| Tính năng / luồng quan trọng mới có số đo (độ trễ, lưu lượng, tỉ lệ lỗi, mức dùng tài nguyên) và cảnh báo khi vượt ngưỡng | API, Service, Hạ tầng | Review thủ công | Cần người | Review PR; Sau deploy | Luồng quan trọng mới |
| Health check kiểm được các phụ thuộc chính (DB, cache, hàng đợi) | API, Service | Smoke test sau deploy ([[Deploy - Quy trình triển khai#3. Smoke test]]) | Chắc chắn | Sau deploy | Health check, phụ thuộc mới |

## Bẫy

- Bắt lỗi dịch vụ ngoài rồi trả 422 "dữ liệu không hợp lệ" → người dùng sửa mãi dữ liệu đúng, nhóm không biết dịch vụ ngoài đang lỗi.
- Thử lại ngay, không giãn cách, nhiều worker cùng lúc → dồn thêm tải vào dịch vụ đang quá tải.
- Ghi log mức lỗi cho mọi lỗi đầu vào của người dùng → cảnh báo nhiễu, lỗi thật bị chìm.
- Log lỗi ở cả tầng dưới lẫn trình xử lý lỗi chung → một lỗi thành nhiều dòng, đếm lỗi sai. Chỉ log ở nơi xử lý cuối.
- Đổi route / chuyển trang mà health check vẫn gọi đường cũ → 404 → dịch vụ bị coi là không khoẻ → dịch vụ chờ nó (ví dụ cổng vào có `depends_on: condition: service_healthy`) không bật, cả trang sập. Container cũ vẫn giữ trạng thái khoẻ nên không ai thấy tới lần dựng lại. Health check gọi đường dẫn cố định (`/health`), không gọi `/` hay trang có thể đổi.

## Công cụ

- Luật lint xử lý lỗi: ESLint `no-empty`, `@typescript-eslint/no-floating-promises`; Ruff `E722`, `BLE001`, `S110`, `B904`.
- Máy chủ giả để thử dịch vụ ngoài: WireMock, MSW (Mock Service Worker), Playwright `page.route`; Toxiproxy giả lập chậm / đứt kết nối.
- Theo dõi lỗi: Sentry hoặc công cụ tương đương; log và số đo theo nền tảng của dự án.

## Nguồn

- [ISO/IEC 25010](https://www.iso.org/standard/78176.html) (Reliability)
- [RFC 9457 — Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457)
- [AWS Builders' Library — Timeouts, retries, and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)
- [Google SRE Book — Monitoring Distributed Systems (four golden signals)](https://sre.google/sre-book/monitoring-distributed-systems/)
- [OWASP — Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [Stripe — Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
