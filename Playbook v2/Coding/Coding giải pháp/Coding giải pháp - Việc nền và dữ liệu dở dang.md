---
chu_de: coding-giai-phap-viec-nen
cap_nhat: 2026-12-04
---
# Coding giải pháp - Việc nền và dữ liệu dở dang

## Mô tả

**Tác dụng:** việc lâu chạy nền, người dùng biết tiến độ và kết quả ở trang nào cũng nhận; việc lỗi không im lặng; dữ liệu bị bỏ dở (mất mạng, đóng tab, tắt máy, worker chết) được thử lại, quay lui hoặc dọn.

**Dùng khi:** upload lớn, nhập / xuất dữ liệu, gửi mail, gọi dịch vụ ngoài chậm, việc hẹn giờ; thao tác nhiều bước có thể đứt giữa chừng. Giao diện thao tác lâu ở [[Coding - Giao diện#Thao tác lâu]]. Review soi ở [[Review danh mục - Tin cậy và vận hành#Việc nền và lịch chạy]], [[Review đúng chức năng - Bất đồng bộ và đồng thời]].

## Quy ước

### Khung việc nền

Một khung dùng chung: lớp việc nền cơ sở + bảng trạng thái + bộ nghe thông báo gắn sẵn trong layout. Thêm việc mới chỉ viết phần xử lý.

- Request đẩy việc vào hàng đợi **sau commit** ([[Coding - Lỗi, log và phản hồi API#Giao dịch]]), trả 202 + mã việc.
- Bản ghi trạng thái `queued → running → completed / failed`, kèm tiến độ (%, số bước), giữ có hạn (1 ngày).
- Payload chỉ mang id; việc đọc lại dữ liệu khi chạy.
- Việc **chạy lặp lại an toàn**: có thể chạy hai lần (worker chết giữa chừng, hàng đợi giao lại).
- Chỉ người tạo xem được trạng thái việc của mình; người khác / hết hạn → 404.

### Thử lại và lỗi

| Lỗi | Làm |
|---|---|
| Tạm thời (mạng, 5xx, 429, khoá DB) | Thử lại có giới hạn (3 lần, chờ tăng dần: 5 s, 30 s, 2 phút) |
| Thử lại cũng không sửa được (dữ liệu sai, 4xx) | Lỗi ngay, không thử lại, kèm câu cho người dùng |
| Hết lượt thử | Vào danh sách việc lỗi: xem / chạy lại / bỏ được; người dùng thấy câu chung, chi tiết ở log |

### Thông báo tức thì

- Xong → thông báo tới đúng người qua WebSocket, kênh riêng mỗi người; server ký quyền nghe kênh (nghe kênh người khác → 403). Mọi tab đều nhận.
- Lỡ thông báo (tải lại trang, mất mạng) → khi kết nối lại, giao diện hỏi trạng thái các việc đang chờ. Danh sách việc đang chờ lưu ở `sessionStorage`, không ở bộ nhớ trang.
- Thông báo không chứa chi tiết lỗi (stack, SQL).

### Dữ liệu dở dang

Mỗi thao tác nhiều bước có thể đứt giữa chừng thì có **trạng thái** và **việc dọn định kỳ**:

| Dữ liệu | Trạng thái dở | Việc định kỳ |
|---|---|---|
| File upload | `uploading` quá 24 giờ | Huỷ upload, xoá phần đã gửi, xoá bản ghi ([[Coding giải pháp - Upload và kho file]]) |
| File trong kho không có bản ghi | — | So kho với DB, xoá file mồ côi quá X ngày |
| Việc nền | `running` quá thời hạn chạy | Đánh dấu `failed`, đưa vào danh sách lỗi hoặc chạy lại |
| Thao tác nhiều bước (nhập hàng loạt, tạo đơn nhiều bước) | `pending` / `draft` quá hạn | Thử lại bước còn thiếu nếu chạy lặp an toàn; không thì quay lui các bước đã làm |
| Mail | Bảng mail chờ gửi (`pending → sent / failed`) | Gửi lại mail `pending` quá hạn; kèm mã chống gửi trùng ([[Coding giải pháp - Cache, hiệu năng và dịch vụ ngoài#Gọi dịch vụ ngoài]]) |

- Việc dọn chạy lặp lại an toàn, xoá theo lô, ghi log số bản ghi đã xử lý.
- Mail: ghi bản ghi chờ gửi trong cùng giao dịch với dữ liệu, việc nền gửi sau (outbox) → DB rollback thì mail không đi, worker chết thì mail vẫn còn để gửi lại. Mail không thu hồi được: chấp nhận có thể gửi trùng khi không biết lần trước đã đi chưa, hoặc dùng mã chống trùng nếu dịch vụ mail hỗ trợ.

### Việc hẹn giờ và theo dõi

- Việc hẹn giờ chạy bằng một bộ lập lịch, không cron rải rác; không chồng lần, chỉ chạy trên một máy.
- Cảnh báo khi việc **chờ quá lâu** trong hàng đợi (> 5 phút): worker dừng thì người dùng chỉ thấy "đang xử lý" mãi. Cảnh báo khi có việc lỗi mới.
- Biết hậu quả khi hàng đợi dừng lâu (phần upload chờ ghép bị kho xoá sau 24 giờ).
- Có nút "chạy việc thử" / "việc thử lỗi" cho người có quyền để kiểm cả luồng.

## Tuỳ chọn áp dụng

Áp dụng theo [[Playbook common - Áp dụng vào dự án]].

| Tuỳ chọn | Mặc định | Chọn khác khi | Ở đâu |
|---|---|---|---|
| Hàng đợi | Của framework, backend Redis | Ít việc, không có Redis → bảng DB | Cấu hình queue |
| Thông báo tức thì | WebSocket kênh riêng | Ít người dùng, không cần tức thì → hỏi trạng thái định kỳ (5–10 s) | Layout giao diện |
| Thời hạn giữ trạng thái việc | 1 ngày | Báo cáo xuất file cần tải lại sau → 7 ngày | Việc dọn |
| Mail | Qua bảng chờ gửi (outbox) | Mail không quan trọng (thông báo phụ) → đẩy việc nền thẳng sau commit | Lớp bọc mail |

## Thiết lập

| Việc | Laravel | Python | Node |
|---|---|---|---|
| Hàng đợi, theo dõi | Queue + Horizon | Celery + Flower | BullMQ + Bull Board |
| Thử lại | `$tries`, `backoff()`; lỗi ngay: `$this->fail()` | `autoretry_for`, `retry_backoff`, `max_retries` | `attempts`, `backoff`; lỗi ngay: `UnrecoverableError` |
| Lịch chạy không chồng, một máy | `->withoutOverlapping()->onOneServer()` | Celery beat + khoá Redis | Job lặp của BullMQ (một bản ghi lịch duy nhất) |
| Thông báo tức thì, kênh riêng | Reverb / Pusher + Echo, `private` channel | Django Channels | Socket.IO, room theo user |

Tên API theo tài liệu chính thức, **chưa chạy thử** trên dự án thật.

## Bẫy

- Sửa code việc nền mà không khởi động lại worker → worker chạy code cũ trong bộ nhớ.
- Thời hạn chạy của việc ≥ thời gian hàng đợi giữ việc → việc bị giao lại cho worker khác khi đang chạy, chạy hai lần.
- Việc đẩy trong giao dịch, chạy trước commit → đọc dữ liệu chưa có.
- Thử lại mọi lỗi kể cả dữ liệu sai → lặp vô ích, lấp hàng đợi.
- Chỉ xử lý "đóng tab" ở giao diện (`beforeunload`) → tắt máy, mất mạng vẫn để lại dữ liệu dở; phải có việc dọn phía server.

## Nguồn

- [Laravel — Queues](https://laravel.com/docs/queues), [Task Scheduling](https://laravel.com/docs/scheduling)
- [Celery — Tasks](https://docs.celeryq.dev/en/stable/userguide/tasks.html)
- [BullMQ](https://docs.bullmq.io/)
- [Transactional outbox pattern](https://microservices.io/patterns/data/transactional-outbox.html)
